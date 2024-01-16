PGXN Manager Database API
=========================

This is the documentation of the PGXN database functions available to the "pgxn" user, which is the database user as which the app will connect to the database. It's generated using [`gendoc`](http://github.com/theory/pgxn-manager/blob/master/bin/gendoc), a simple SQL file parser that looks for function declarations and embedded [MultiMarkdown](http://fletcherpenney.net/multimarkdown/users_guide/multimarkdown_syntax_guide/). It is then run through `MultiMarkdown.pl` to generate HTML for this page. (Alas, the [GitHub markup library](http://github.com/github/markup) does not (yet) support MultiMarkdown).

<h1 id="pgxnmanagerdatabaseapi">PGXN Manager Database API</h1>

<h2 id="contents">Contents</h2>

<ul>
<li>public</li>
<li> <a href="#rand_str_of_len"><code>rand_str_of_len</code></a></li>
<li> <a href="#forgot_password"><code>forgot_password</code></a></li>
<li> <a href="#json_key"><code>json_key</code></a></li>
<li> <a href="#json_value"><code>json_value</code></a></li>
<li> <a href="#grant_coownership"><code>grant_coownership</code></a></li>
<li> <a href="#revoke_coownership"><code>revoke_coownership</code></a></li>
<li> <a href="#transfer_ownership"><code>transfer_ownership</code></a></li>
<li> <a href="#is_admin"><code>is_admin</code></a></li>
<li> <a href="#insert_mirror"><code>insert_mirror</code></a></li>
<li> <a href="#update_mirror"><code>update_mirror</code></a></li>
<li> <a href="#delete_mirror"><code>delete_mirror</code></a></li>
<li> <a href="#munge_email"><code>munge_email</code></a></li>
<li> <a href="#get_mirrors_json"><code>get_mirrors_json</code></a></li>
<li> <a href="#extension_json"><code>extension_json</code></a></li>
<li> <a href="#utc_date"><code>utc_date</code></a></li>
<li> <a href="#dist_json"><code>dist_json</code></a></li>
<li> <a href="#tag_json"><code>tag_json</code></a></li>
<li> <a href="#user_json"><code>user_json</code></a></li>
<li> <a href="#tag_stats_json"><code>tag_stats_json</code></a></li>
<li> <a href="#user_stats_json"><code>user_stats_json</code></a></li>
<li> <a href="#extension_stats_json"><code>extension_stats_json</code></a></li>
<li> <a href="#dist_stats_json"><code>dist_stats_json</code></a></li>
<li> <a href="#summary_stats_json"><code>summary_stats_json</code></a></li>
<li> <a href="#all_stats_json"><code>all_stats_json</code></a></li>
<li> <a href="#get_distribution"><code>get_distribution</code></a></li>
<li> <a href="#check_dist_version"><code>check_dist_version</code></a></li>
<li> <a href="#add_distribution"><code>add_distribution</code></a></li>
<li> <a href="#update_distribution"><code>update_distribution</code></a></li>
<li> <a href="#insert_user"><code>insert_user</code></a></li>
<li> <a href="#change_password"><code>change_password</code></a></li>
<li> <a href="#clear_password"><code>clear_password</code></a></li>
<li> <a href="#update_user"><code>update_user</code></a></li>
<li> <a href="#log_visit"><code>log_visit</code></a></li>
<li> <a href="#set_user_status"><code>set_user_status</code></a></li>
<li> <a href="#set_user_admin"><code>set_user_admin</code></a></li>
<li> <a href="#authenticate_user"><code>authenticate_user</code></a></li>
<li> <a href="#reset_password"><code>reset_password</code></a></li>
</ul>

<h2 id="public">public</h2>

<h3 id="rand_str_of_len"><code>rand_str_of_len</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN string_length INTEGER</dd>

<dt>Returns</dt>
<dd><p>TEXT</p>

<p>% SELECT rand_str_of_len(12);
 rand_str_of_len
─────────────────
 i5cvbMF849hp</p></dd>
</dl>

<p>Returns a random string of ASCII alphanumeric characters of the specified
length. Borrowed <a href="https://www.depesz.com/2007/06/25/random-text-record-identifiers/">from
Depesz</a>.
Used internally by <code>forgot_password()</code> to generate tokens.</p>

<h3 id="forgot_password"><code>forgot_password</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN nick LABEL</dd>

<dt>Returns</dt>
<dd><p>TEXT</p>

<p>% SELECT forgot_password(&#8216;theory&#8217;);
 forgot_password<br />
──────────────────────────────
 {G8Gxz,justatheory@pgxn.org}</p></dd>
</dl>

<p>Creates a password reset token for the specified nickname. The user must be
active. The return value is a two-element array. The first value is the token,
and the second the email address of the user. The token will be set to expire
1 day from creation. Returns <code>NULL</code> if the token cannot be created (because no
user exists for the specified nickname or the user is not ative).</p>

<h3 id="json_key"><code>json_key</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN string TEXT</dd>

<dt>Returns</dt>
<dd><p>TEXT</p>

<p>% SELECT json_key(&#8216;foo&#8217;);
 json_key
──────────
 &#8220;foo&#8221;</p></dd>
</dl>

<p>Like <code>json_string()</code>, this function encodes a text value as a JSON string and
returns the string. The difference is that <code>NULL</code> is treated as illegal
(because it cannot be used as a JSON key) and will thus throw an exception.</p>

<h3 id="json_value"><code>json_value</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN val TEXT</dd>
</dl>

<ul>
<li> IN def TEXT DEFAULT &#8216;null&#8217;</li>
</ul>

<dl>
<dt>Returns</dt>
<dd><p>TEXT</p>

<p>% SELECT json_value(&#8216;foo&#8217;), json_value(NULL), json_value(NULL, &#8216;default&#8217;),
 json_value(NULL, NULL);
 json_value │ json_value │ json_value │ json_value
────────────┼────────────┼────────────┼────────────
 &#8220;foo&#8221;  │ null  │ default │</p></dd>
</dl>

<p>Encodes a text value as a JSON string. If the string is <code>NULL</code>, the second
argument will be used as a fallback. If there is no second argument, it will
fall back to &#8220;null&#8221;.</p>

<h3 id="grant_coownership"><code>grant_coownership</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN nick LABEL</dd>
</dl>

<ul>
<li> IN coowner LABEL</li>
<li> IN exts TEXT[]</li>
</ul>

<dl>
<dt>Returns</dt>
<dd><p>BOOLEAN</p>

<p>% SELECT grant_coownership(&#8216;theory&#8217;, &#8216;strongrrl&#8217;, ARRAY[&#8216;pair&#8217;, &#8216;pgtap&#8217;]);
 grant_coownership
───────────────────
 t</p></dd>
</dl>

<p>Grants co-ownership to one or more extensions. The first argument is the
nickname of the uesr inserting the co-owner. Said user must either be and
admin or own <em>all</em> of the specified extensions. The second argument is the
nickname of the user being granted co-ownership. This name must not be the
same name as the owner. The third argument is an array of the names of the
extensions to which co-ownership is to be granted.</p>

<h3 id="revoke_coownership"><code>revoke_coownership</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN nick LABEL</dd>
</dl>

<ul>
<li> IN coowner LABEL</li>
<li> IN exts TEXT[]</li>
</ul>

<dl>
<dt>Returns</dt>
<dd><p>BOOLEAN</p>

<p>% SELECT revoke_coownership(&#8216;theory&#8217;, &#8216;strongrrl&#8217;, ARRAY[&#8216;pair&#8217;, &#8216;pgtap&#8217;]);
 revoke_coownership
────────────────────
 t</p></dd>
</dl>

<p>Remove co-ownership permission to the specified extensions. The first argument
is the nickname of the user removing co-ownership. Said user must either be
and admin, own <em>all</em> of the specified extensions, or be removing co-ownership
from itself. The second argument is the nickname of the user being for whom
co-ownership is being removed. The third argument is an array of the names of
the extensions from which co-ownership is to be removed.</p>

<h3 id="transfer_ownership"><code>transfer_ownership</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN nick LABEL</dd>
</dl>

<ul>
<li> IN newowner LABEL</li>
<li> IN exts TEXT[]</li>
</ul>

<dl>
<dt>Returns</dt>
<dd><p>BOOLEAN</p>

<p>% SELECT transfer_ownership(&#8216;theory&#8217;, &#8216;strongrrl&#8217;, ARRAY[&#8216;pair&#8217;, &#8216;pgtap&#8217;]);
 transfer_ownership
────────────────────
 t</p></dd>
</dl>

<p>Transfer ownership of the specified extensions to a new owner. The first
argument is the nickname of the uesr performing the transfer. Said user must
either be and admin or own <em>all</em> of the specified extensions. The second
argument is the nickname of the user being given ownership. This name must not
be the same name as the owner. The third argument is an array of the names of
the extensions to which ownership is to be transfered.</p>

<h3 id="is_admin"><code>is_admin</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN nick LABEL</dd>

<dt>Returns</dt>
<dd><p>BOOLEAN</p>

<p>SELECT is_admin(&#8216;username&#8217;);</p></dd>
</dl>

<p>Returns true if the named user is an admin, and false if not.</p>

<h3 id="insert_mirror"><code>insert_mirror</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN admin LABEL</dd>
</dl>

<ul>
<li> IN uri URI</li>
<li> IN frequency TEXT</li>
<li> IN location TEXT</li>
<li> IN organization TEXT</li>
<li> IN timezone TIMEZONE</li>
<li> IN email EMAIL</li>
<li> IN bandwidth TEXT</li>
<li> IN src URI</li>
<li> IN rsync URI DEFAULT NULL</li>
<li> IN notes TEXT DEFAULT NULL</li>
</ul>

<dl>
<dt>Returns</dt>
<dd><p>BOOLEAN</p>

<p>% SELECT insert_mirror(
admin  := &#8216;theory&#8217;,
uri   := &#8216;https://kineticode.com/pgxn/&#8217;,
frequency := &#8216;hourly&#8217;,
location  := &#8216;Portland, OR, USA&#8217;,
bandwidth := &#8216;10MBps&#8217;,
organization := &#8216;Kineticode, Inc.&#8217;,
timezone  := &#8216;America/Los_Angeles&#8217;,
email  := &#8216;pgxn@kineticode.com&#8217;,
src   := &#8216;rsync://master.pgxn.org/pgxn/&#8217;,
rsync  := &#8216;rsync://pgxn.kineticode.com/pgxn/&#8217;,
notes  := &#8216;This is a note&#8217;
);
 insert_mirror
───────────────
 t
(1 row)</p></dd>
</dl>

<p>Inserts a mirror. The user specified as the first parameter must be an
administrator or else an exception will be thrown. All arguments are required
except <code>rsync</code> and <code>notes</code>. Returns true on succesful insert and false on
failure (probably impossible, normally an exception will be thrown on
failure).</p>

<h3 id="update_mirror"><code>update_mirror</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN admin LABEL</dd>
</dl>

<ul>
<li> IN old_uri URI</li>
<li> IN uri URI DEFAULT NULL</li>
<li> IN frequency TEXT DEFAULT NULL</li>
<li> IN location TEXT DEFAULT NULL</li>
<li> IN organization TEXT DEFAULT NULL</li>
<li> IN timezone TIMEZONE DEFAULT NULL</li>
<li> IN email EMAIL DEFAULT NULL</li>
<li> IN bandwidth TEXT DEFAULT NULL</li>
<li> IN src URI DEFAULT NULL</li>
<li> IN rsync URI DEFAULT NULL</li>
<li> IN notes TEXT DEFAULT NULL</li>
</ul>

<dl>
<dt>Returns</dt>
<dd><p>BOOLEAN</p>

<p>% SELECT udpate_mirror(
admin  := &#8216;theory&#8217;,
old_uri  := &#8216;https://kineticode.com/pgxn/&#8217;,
uri   := &#8216;https://pgxn.kineticode.com/&#8217;,
frequency := &#8216;hourly&#8217;,
location  := &#8216;Portland, OR, USA&#8217;,
bandwidth := &#8216;10MBps&#8217;,
organization := &#8216;Kineticode, Inc.&#8217;,
timezone  := &#8216;America/Los_Angeles&#8217;,
email  := &#8216;pgxn@kineticode.com&#8217;,
src   := &#8216;rsync://master.pgxn.org/pgxn/&#8217;,
rsync  := &#8216;rsync://pgxn.kineticode.com/pgxn/&#8217;,
notes  := &#8216;This is a note&#8217;
);
 update_mirror
───────────────
 t
(1 row)</p></dd>
</dl>

<p>Updates a mirror. The user specified as the first parameter must be an
administrator or else an exception will be thrown. The <code>old_uri</code> parameter
must contain the existing URI of the mirror and is required. All other
paramters are optional. Returns true on succesful update and false on failure,
which will happen if the existing URI cannot be found in the database.</p>

<h3 id="delete_mirror"><code>delete_mirror</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN deleter LABEL</dd>
</dl>

<ul>
<li> IN uri URI</li>
</ul>

<dl>
<dt>Returns</dt>
<dd><p>BOOLEAN</p>

<p>% SELECT delete_mirror(&#8216;theory&#8217;, &#8216;https://kineticode.com/pgxn/&#8217;);
 delete_mirror
───────────────
 t</p></dd>
</dl>

<p>Deletes a mirror. The user specified as the first parameter must be an
administrator or else an exception will be thrown. Returns true if the
specified mirror was deleted and false if not.</p>

<h3 id="munge_email"><code>munge_email</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN email EMAIL</dd>

<dt>Returns</dt>
<dd><p>TEXT</p>

<p>% SELECT munge_email(&#8216;foo@bar.com&#8217;);
 munge_email
─────────────
 bar.com|foo</p></dd>
</dl>

<p>Munges an email address. This is for use in <code>mirrors.json</code>, just to have a bit
of obfuscation. All it does is move the username to the end, separated from
the domain name by a pipe. So &#8220;foo@bar.com&#8221; becomes &#8220;bar.com|foo&#8221;.</p>

<h3 id="get_mirrors_json"><code>get_mirrors_json</code></h3>

<dl>
<dt>Returns</dt>
<dd><p>TEXT</p>

<p>% SELECT get_mirrors_json();
get_mirrors_json<br />
─────────────────────────────────────────────────
 [            ↵
{           ↵
 &#8220;uri&#8221;: &#8220;https://example.com/pgxn/&#8221;,  ↵
 &#8220;frequency&#8221;: &#8220;hourly&#8221;,     ↵
 &#8220;location&#8221;: &#8220;Portland, OR, USA&#8221;,   ↵
 &#8220;organization&#8221;: &#8220;Kineticode, Inc.&#8221;,  ↵
 &#8220;timezone&#8221;: &#8220;America/Los_Angeles&#8221;,  ↵
 &#8220;email&#8221;: &#8220;example.com|pgxn&#8221;,    ↵
 &#8220;bandwidth&#8221;: &#8220;10MBps&#8221;,     ↵
 &#8220;src&#8221;: &#8220;rsync://master.pgxn.org/pgxn/&#8221; ↵
},           ↵
{           ↵
 &#8220;uri&#8221;: &#8220;https://pgxn.example.net/&#8221;,  ↵
 &#8220;frequency&#8221;: &#8220;daily&#8221;,     ↵
 &#8220;location&#8221;: &#8220;Portland, OR, USA&#8221;,   ↵
 &#8220;organization&#8221;: &#8220;David E. Wheeler&#8221;,  ↵
 &#8220;timezone&#8221;: &#8220;America/Los_Angeles&#8221;,  ↵
 &#8220;email&#8221;: &#8220;example.net|pgxn&#8221;,    ↵
 &#8220;bandwidth&#8221;: &#8220;Cable&#8221;,     ↵
 &#8220;src&#8221;: &#8220;rsync://master.pgxn.org/pgxn/&#8221;, ↵
 &#8220;rsync&#8221;: &#8220;rsync://master.pgxn.org/pgxn/&#8221;,↵
 &#8220;notes&#8221;: &#8220;These be some notes, yo&#8221;  ↵
}           ↵
 ]            ↵</p></dd>
</dl>

<p>Returns the JSON for the <code>mirrors.json</code> file. The format is an array of JSON
objects. All the required fields will be present, and the optional fields
&#8220;rsync&#8221; and &#8220;notes&#8221; will be present only if they have values.</p>

<h3 id="extension_json"><code>extension_json</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN dist TERM</dd>
</dl>

<ul>
<li> IN version SEMVER</li>
</ul>

<dl>
<dt>Returns</dt>
<dd><p>TABLE (
extension TERM,
json TEXT
)</p>

<p>% SELECT * FROM extension_json(&#8216;pair&#8217;, &#8216;1.2.0&#8217;);
 extension │         json<br />
───────────┼──────────────────────────────────────────────────────────────────────
 pair  │ {                 ↵
 │ &#8220;extension&#8221;: &#8220;pair&#8221;,            ↵
 │ &#8220;latest&#8221;: &#8220;testing&#8221;,            ↵
 │ &#8220;stable&#8221;: { &#8220;dist&#8221;: &#8220;pair&#8221;, &#8220;version&#8221;: &#8220;1.0.0&#8221; },    ↵
 │ &#8220;testing&#8221;: { &#8220;dist&#8221;: &#8220;pair&#8221;, &#8220;version&#8221;: &#8220;1.2.0&#8221; },    ↵
 │ &#8220;distributions&#8221;: {            ↵
 │  &#8220;1.2.0&#8221;: [             ↵
 │   { &#8220;dist&#8221;: &#8220;pair&#8221;, &#8220;version&#8221;: &#8220;1.2.0&#8221;, &#8220;status&#8221;: &#8220;testing&#8221; }↵
 │  ],               ↵
 │  &#8220;1.0.0&#8221;: [             ↵
 │   { &#8220;dist&#8221;: &#8220;pair&#8221;, &#8220;version&#8221;: &#8220;1.0.0&#8221; }      ↵
 │  ],               ↵
 │  &#8220;0.2.2&#8221;: [             ↵
 │   { &#8220;dist&#8221;: &#8220;pair&#8221;, &#8220;version&#8221;: &#8220;0.0.1&#8221;, &#8220;status&#8221;: &#8220;testing&#8221; }↵
 │  ]                ↵
 │ }                ↵
 │ }                 ↵
 │
 trip  │ {                 ↵
 │ &#8220;extension&#8221;: &#8220;trip&#8221;,            ↵
 │ &#8220;latest&#8221;: &#8220;testing&#8221;,            ↵
 │ &#8220;stable&#8221;: { &#8220;dist&#8221;: &#8220;pair&#8221;, &#8220;version&#8221;: &#8220;1.0.0&#8221; },    ↵
 │ &#8220;testing&#8221;: { &#8220;dist&#8221;: &#8220;pair&#8221;, &#8220;version&#8221;: &#8220;1.2.0&#8221; },    ↵
 │ &#8220;distributions&#8221;: {            ↵
 │  &#8220;0.9.10&#8221;: [             ↵
 │   { &#8220;dist&#8221;: &#8220;pair&#8221;, &#8220;version&#8221;: &#8220;1.2.0&#8221;, &#8220;status&#8221;: &#8220;testing&#8221; }↵
 │  ],               ↵
 │  &#8220;0.9.9&#8221;: [             ↵
 │   { &#8220;dist&#8221;: &#8220;pair&#8221;, &#8220;version&#8221;: &#8220;1.0.0&#8221; }      ↵
 │  ],               ↵
 │  &#8220;0.2.1&#8221;: [             ↵
 │   { &#8220;dist&#8221;: &#8220;pair&#8221;, &#8220;version&#8221;: &#8220;0.0.1&#8221;, &#8220;status&#8221;: &#8220;testing&#8221; }↵
 │  ]                ↵
 │ }                ↵
 │ }                 ↵
 │</p></dd>
</dl>

<p>Returns a set of extensions and their JSON metadata for a given distribution
version. In the above example, the &#8220;pair&#8221; and &#8220;trip&#8221; extensions are both in
the &#8220;pair 1.0.0&#8221; distribution. Each has data indicating its latest stable,
testing, and unstable versions (as appropriate) and the distribution details
for every released version in descending by extension version number.</p>

<h3 id="utc_date"><code>utc_date</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN $1 TIMESTAMPTZ</dd>

<dt>Returns</dt>
<dd><p>TEXT</p>

<p>% select utc_date(now());
 utc_date
──────────────────────
 2011&#8211;04&#8211;07T22:42:08Z</p></dd>
</dl>

<p>Returns a string representation of a <code>timestamp with timezone</code> value in UTC
and formatted in strict ISO-8601 format, always with the ending &#8220;Z&#8221; for &#8220;Zulu
time&#8221; (UTC).</p>

<h3 id="dist_json"><code>dist_json</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN dist TERM</dd>

<dt>Returns</dt>
<dd><p>TEXT</p>

<p>% SELECT * FROM dist_json(&#8216;pair&#8217;);
 dist_json
────────────────────────────────────────────────────────────────
 {                ↵
&#8220;name&#8221;: &#8220;pair&#8221;,           ↵
&#8220;releases&#8221;: {            ↵
 &#8220;stable&#8221;: [            ↵
 {&#8220;version&#8221;: &#8220;0.1.1&#8221;, &#8220;date&#8221;: &#8220;2010&#8211;10&#8211;29T22:44:42Z&#8221;},↵
 {&#8220;version&#8221;: &#8220;0.1.0&#8221;, &#8220;date&#8221;: &#8220;2010&#8211;10&#8211;19T03:59:54Z&#8221;} ↵
 ]              ↵
}               ↵
 }                ↵</p></dd>
</dl>

<p>Returns a JSON string describing a distribution, including all of its released
versions and their dates.</p>

<h3 id="tag_json"><code>tag_json</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN dist TERM</dd>
</dl>

<ul>
<li> IN version SEMVER</li>
</ul>

<dl>
<dt>Returns</dt>
<dd><p>TABLE (
tag TAG,
json TEXT
)</p>

<p>% SELECT * FROM tag_json(&#8216;pair&#8217;, &#8216;0.1.0&#8217;);
tag  │        json<br />
───────────────────┼───────────────────────────────────────────────────────────────────
 key value   │ {                ↵
 │ &#8220;tag&#8221;: &#8220;key value&#8221;,           ↵
 │ &#8220;releases&#8221;: {             ↵
 │  &#8220;pair&#8221;: {             ↵
 │   &#8220;stable&#8221;: [            ↵
 │    {&#8220;version&#8221;: &#8220;0.1.1&#8221;, &#8220;date&#8221;: &#8220;2010&#8211;10&#8211;29T22:44:42Z&#8221;} ↵
 │   ]              ↵
 │  },               ↵
 │  &#8220;trip&#8221;: {             ↵
 │   &#8220;stable&#8221;: [            ↵
 │    {&#8220;version&#8221;: &#8220;0.0.1&#8221;, &#8220;date&#8221;: &#8220;2010&#8211;09&#8211;25T15:48:39Z&#8221;} ↵
 │   ]              ↵
 │  }               ↵
 │ }                ↵
 │ }                ↵
 │
 ordered pair  │ {                ↵
 │ &#8220;tag&#8221;: &#8220;ordered pair&#8221;,          ↵
 │ &#8220;releases&#8221;: {             ↵
 │  &#8220;pair&#8221;: {             ↵
 │   &#8220;stable&#8221;: [            ↵
 │    {&#8220;version&#8221;: &#8220;0.1.1&#8221;, &#8220;date&#8221;: &#8220;2010&#8211;10&#8211;29T22:44:42Z&#8221;},↵
 │    {&#8220;version&#8221;: &#8220;0.1.0&#8221;, &#8220;date&#8221;: &#8220;2010&#8211;10&#8211;19T03:59:54Z&#8221;} ↵
 │   ],              ↵
 │   &#8220;testing&#8221;: [           ↵
 │    {&#8220;version&#8221;: &#8220;0.0.5&#8221;, &#8220;date&#8221;: &#8220;2010&#8211;10&#8211;10T14:35:18Z&#8221;} ↵
 │   ]              ↵
 │  }               ↵
 │ }                ↵
 │ }                ↵
 │</p></dd>
</dl>

<p>For a given distribution and version, returns a set of tags and the JSON to
describe them. In this example, pair 0.1.0 has two tags. The tag &quot;key value &quot;
is associated with pgtap 0.1.1 and trip 0.0.1. The tag &#8220;ordered pair&#8221;, on the
other hand, is associcated with three versions of the &#8220;pair&#8221; distribution, as
well.</p>

<h3 id="user_json"><code>user_json</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN nickname LABEL</dd>

<dt>Returns</dt>
<dd><p>TEXT</p>

<p>% SELECT user_json(&#8216;theory&#8217;);
user_json
───────────────────────────────────────────────────────────────────
 {                ↵
&#8220;nickname&#8221;: &#8220;theory&#8221;,           ↵
&#8220;name&#8221;: &#8220;David E. Wheeler&#8221;,         ↵
&#8220;email&#8221;: &#8220;david@justatheory.com&#8221;,        ↵
&#8220;uri&#8221;: &#8220;https://justatheory.com/&#8221;,        ↵
&#8220;twitter&#8221;: &#8220;theory&#8221;,           ↵
&#8220;releases&#8221;: {             ↵
 &#8220;pair&#8221;: {             ↵
 &#8220;stable&#8221;: [            ↵
 {&#8220;version&#8221;: &#8220;0.1.1&#8221;, &#8220;date&#8221;: &#8220;2010&#8211;10&#8211;29T22:44:42Z&#8221;},↵
 {&#8220;version&#8221;: &#8220;0.1.0&#8221;, &#8220;date&#8221;: &#8220;2010&#8211;10&#8211;19T03:59:54Z&#8221;} ↵
 ]              ↵
 },               ↵
 &#8220;pgTAP&#8221;: {             ↵
 &#8220;stable&#8221;: [            ↵
 {&#8220;version&#8221;: &#8220;0.25.0&#8221;, &#8220;date&#8221;: &#8220;2011&#8211;02&#8211;02T03:25:17Z&#8221;}↵
 ]              ↵
 }               ↵
}                ↵
 }                ↵</p></dd>
</dl>

<p>Returns a JSON string describing the given user, including all versions and
release dates of the distributions the user owns. The included distribution
versions are only the versions owned by the user; if someone else uploaded a
different version of the distribution, that version will not be owned by this
user and thus not included in the JSON.</p>

<h3 id="tag_stats_json"><code>tag_stats_json</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN num_popular INT DEFAULT 56</dd>

<dt>Returns</dt>
<dd><p>TEXT</p>

<p>% select tag_stats_json(4);
tag_stats_json
──────────────────────────────────────────────
 {           ↵
&#8220;count&#8221;: 212,       ↵
&#8220;popular&#8221;: [        ↵
 {&#8220;tag&#8221;: &#8220;data types&#8221;, &#8220;dists&#8221;: 4}, ↵
 {&#8220;tag&#8221;: &#8220;key value&#8221;, &#8220;dists&#8221;: 2},  ↵
 {&#8220;tag&#8221;: &#8220;france&#8221;, &#8220;dists&#8221;: 1},  ↵
 {&#8220;tag&#8221;: &#8220;key value pair&#8221;, &#8220;dists&#8221;: 1} ↵
]          ↵
 }           ↵</p></dd>
</dl>

<p>Returns a JSON representation of tag statistics. These include:</p>

<ul>
<li><code>count</code>: A count of all tags in the database.</li>
<li><code>popular</code>: A list of the most used tags in the system, listed in descending
order by the number of uses.</li>
</ul>

<p>Pass in the optional <code>num_popular</code> parameter to limit the number of tags that
appear in the popular list. The default limit is 56.</p>

<h3 id="user_stats_json"><code>user_stats_json</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN num_prolific INT DEFAULT 56</dd>

<dt>Returns</dt>
<dd><p>TEXT</p>

<p>% select user_stats_json();
 user_stats_json
──────────────────────────────────────────────────────────────────────────────────────
 {                     ↵
&#8220;count&#8221;: 256,                 ↵
&#8220;prolific&#8221;: [                 ↵
 {&#8220;nickname&#8221;: &#8220;theory&#8221;, &#8220;name&#8221;: &#8220;David E. Wheeler&#8221;, &#8220;dists&#8221;: 3, &#8220;releases&#8221;: 4},↵
 {&#8220;nickname&#8221;: &#8220;daamien&#8221;, &#8220;name&#8221;: &#8220;damien clochard&#8221;, &#8220;dists&#8221;: 1, &#8220;releases&#8221;: 2},↵
 {&#8220;nickname&#8221;: &#8220;umitanuki&#8221;, &#8220;name&#8221;: &#8220;Hitoshi Harada&#8221;, &#8220;dists&#8221;: 1, &#8220;releases&#8221;: 1}↵
]                    ↵
 }                     ↵</p></dd>
</dl>

<p>Returns a JSON string with user statistics. These include:</p>

<ul>
<li><code>count</code>: A count of the number of users in the database.</li>
<li><code>prolific</code>: A list of the most prolific users, measured by the number of
distributions they&#8217;ve released. A count of the number of <em>releases</em> is
also included, though it does not determine prolificness.</li>
</ul>

<p>Pass in the optional <code>num_prolific</code> parameter to limit the number of user that
appear in the prolific list. The default limit is 56.</p>

<h3 id="extension_stats_json"><code>extension_stats_json</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN num_recent INT DEFAULT 56</dd>

<dt>Returns</dt>
<dd><p>TEXT</p>

<p>% select extension_stats_json();
 extension_stats_json
───────────────────────────────────────────────────────────────────────────────
 {                   ↵
&#8220;count&#8221;: 125,                ↵
&#8220;recent&#8221;: [                ↵
 {                  ↵
 &#8220;extension&#8221;: &#8220;countnulls&#8221;,           ↵
 &#8220;abstract&#8221;: &#8220;Simple function to count the number of NULL arguments&#8221;,↵
 &#8220;ext_version&#8221;: &#8220;1.0.0&#8221;,            ↵
 &#8220;dist&#8221;: &#8220;countnulls&#8221;,            ↵
 &#8220;version&#8221;: &#8220;1.0.0&#8221;,             ↵
 &#8220;date&#8221;: &#8220;2011&#8211;03&#8211;15T16:44:26Z&#8221;,          ↵
 &#8220;user&#8221;: &#8220;alexk&#8221;,             ↵
 &#8220;user_name&#8221;: &#8220;Alexey Klyukin&#8221;          ↵
 },                  ↵
 {                  ↵
 &#8220;extension&#8221;: &#8220;pgtap&#8221;,            ↵
 &#8220;abstract&#8221;: &#8220;Unit testing for PostgreSQL&#8221;,       ↵
 &#8220;ext_version&#8221;: &#8220;0.25.0&#8221;,           ↵
 &#8220;dist&#8221;: &#8220;pgTAP&#8221;,             ↵
 &#8220;version&#8221;: &#8220;0.25.0&#8221;,            ↵
 &#8220;date&#8221;: &#8220;2011&#8211;02&#8211;02T03:25:17Z&#8221;,          ↵
 &#8220;user&#8221;: &#8220;theory&#8221;,             ↵
 &#8220;user_name&#8221;: &#8220;David E. Wheeler&#8221;          ↵
 },                  ↵
 {                  ↵
 &#8220;extension&#8221;: &#8220;pg_french_datatypes&#8221;,         ↵
 &#8220;abstract&#8221;: &#8220;french-centric data type&#8221;,        ↵
 &#8220;ext_version&#8221;: &#8220;0.1.1&#8221;,            ↵
 &#8220;dist&#8221;: &#8220;pg_french_datatypes&#8221;,          ↵
 &#8220;version&#8221;: &#8220;0.1.1&#8221;,             ↵
 &#8220;date&#8221;: &#8220;2011&#8211;01&#8211;30T16:51:16Z&#8221;,          ↵
 &#8220;user&#8221;: &#8220;daamien&#8221;,             ↵
 &#8220;user_name&#8221;: &#8220;damien clochard&#8221;          ↵
 }                  ↵</p></dd>
</dl>

<p>Returns a JSON string containing extension statitics. These include:</p>

<ul>
<li><code>count</code>: A count of the number of extensions in the database.</li>
<li><code>recent</code>: A list of recently-released extensions sorted in reverse
chronlogical order.</li>
</ul>

<p>Pass in the optional <code>num_recent</code> parameter to limit the number of extensions
that appear in the recent list. The default limit is 56.</p>

<h3 id="dist_stats_json"><code>dist_stats_json</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN num_recent INT DEFAULT 56</dd>

<dt>Returns</dt>
<dd><p>TEXT</p>

<p>% select dist_stats_json(3);
dist_stats_json
───────────────────────────────────────────────────────────────────────────────
 {                   ↵
&#8220;count&#8221;: 92,                ↵
&#8220;releases&#8221;: 345,               ↵
&#8220;recent&#8221;: [                ↵
 {                  ↵
 &#8220;dist&#8221;: &#8220;countnulls&#8221;,            ↵
 &#8220;version&#8221;: &#8220;1.0.0&#8221;,             ↵
 &#8220;abstract&#8221;: &#8220;Simple function to count the number of NULL arguments&#8221;,↵
 &#8220;date&#8221;: &#8220;2011&#8211;03&#8211;15T16:44:26Z&#8221;,          ↵
 &#8220;user&#8221;: &#8220;alexk&#8221;,             ↵
 &#8220;user_name&#8221;: &#8220;Alexey Klyukin&#8221;          ↵
 },                  ↵
 {                  ↵
 &#8220;dist&#8221;: &#8220;pgTAP&#8221;,             ↵
 &#8220;version&#8221;: &#8220;0.25.0&#8221;,            ↵
 &#8220;abstract&#8221;: &#8220;Unit testing for PostgreSQL&#8221;,       ↵
 &#8220;date&#8221;: &#8220;2011&#8211;02&#8211;02T03:25:17Z&#8221;,          ↵
 &#8220;user&#8221;: &#8220;theory&#8221;,             ↵
 &#8220;user_name&#8221;: &#8220;David E. Wheeler&#8221;          ↵
 },                  ↵
 {                  ↵
 &#8220;dist&#8221;: &#8220;pg_french_datatypes&#8221;,          ↵
 &#8220;version&#8221;: &#8220;0.1.1&#8221;,             ↵
 &#8220;abstract&#8221;: &#8220;french-centric data type&#8221;,        ↵
 &#8220;date&#8221;: &#8220;2011&#8211;01&#8211;30T16:51:16Z&#8221;,          ↵
 &#8220;user&#8221;: &#8220;daamien&#8221;,             ↵
 &#8220;user_name&#8221;: &#8220;damien clochard&#8221;          ↵
 }                  ↵
]                   ↵
 }                   ↵</p></dd>
</dl>

<p>Returns a JSON string containing distribution statitics. These include:</p>

<ul>
<li><code>count</code>: A count of the number of distributions in the database.</li>
<li><code>releases</code>: A count of all releases of all distributions in the database.</li>
<li><code>recent</code>: A list of recently-released distributions sorted in reverse
chronlogical order.</li>
</ul>

<p>Pass in the optional <code>num_recent</code> parameter to limit the number of
distributions that appear in the recent list. The default limit is 56.</p>

<h3 id="summary_stats_json"><code>summary_stats_json</code></h3>

<dl>
<dt>Returns</dt>
<dd><p>TEXT</p>

<p>% select summary_stats_json();
summary_stats_json
────────────────────────
 {      ↵
 &#8220;dists&#8221;: 92,  ↵
 &#8220;releases&#8221;: 345, ↵
 &#8220;extensions&#8221;: 125,↵
 &#8220;users&#8221;: 256,  ↵
 &#8220;tags&#8221;: 112,  ↵
 &#8220;mirrors&#8221;: 8  ↵
 }      ↵</p></dd>
</dl>

<p>Returns a JSON string containing basic statistics about the system. These include:</p>

<ul>
<li><code>dists</code>: Number of distributions.</li>
<li><code>releases</code>: Number of releases of distributions.</li>
<li><code>extensions</code>: Number of extensions.</li>
<li><code>users</code>: Number of users.</li>
<li><code>mirrors</code>: Number of mirrors.</li>
</ul>

<p>Pass in the optional <code>num_to_list</code> parameter to limit the number of objects
that will appear in the recent/popular/prolific lists in the results. The
default limit is 56.</p>

<h3 id="all_stats_json"><code>all_stats_json</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN num_to_list INT DEFAULT 56</dd>

<dt>Returns</dt>
<dd><p>TABLE (
stats_name TEXT,
json TEXT
)</p>

<p>% select all_stats_json();
 stats_name │         json
──────────────┼─────────────────────────────────────────────────────────────
 dist   | {               ↵
 │ &#8220;count&#8221;: 92,           ↵
 │ &#8220;releases&#8221;: 345,          ↵
 │ &#8220;recent&#8221;: [            ↵
 │  {             ↵
 │   &#8220;dist&#8221;: &#8220;pair&#8221;,         ↵
 │   &#8220;version&#8221;: &#8220;0.0.1&#8221;,        ↵
 │   &#8220;abstract&#8221;: &#8220;Ordered pair&#8221;,      ↵
 │   &#8220;date&#8221;: &#8220;2011&#8211;03&#8211;15T16:44:26Z&#8221;,     ↵
 │   &#8220;user&#8221;: &#8220;theory&#8221;,         ↵
 │   &#8220;user_name&#8221;: &#8220;David Wheeler&#8221;      ↵
 │  },             ↵
 │  {             ↵
 │   &#8220;dist&#8221;: &#8220;pg_french_datatypes&#8221;,     ↵
 │   &#8220;version&#8221;: &#8220;0.1.1&#8221;,        ↵
 │   &#8220;abstract&#8221;: &#8220;french-centric data type&#8221;,   ↵
 │   &#8220;date&#8221;: &#8220;2011&#8211;01&#8211;30T16:51:16Z&#8221;,     ↵
 │   &#8220;user&#8221;: &#8220;daamien&#8221;,        ↵
 │   &#8220;user_name&#8221;: &#8220;damien clochard&#8221;     ↵
 │  }             ↵
 │ ]              ↵
 │ }               ↵
 extension │               ↵
 │ {               ↵
 │ &#8220;count&#8221;: 125,           ↵
 │ &#8220;recent&#8221;: [            ↵
 │  {             ↵
 │   &#8220;extension&#8221;: &#8220;pair&#8221;,        ↵
 │   &#8220;abstract&#8221;: &#8220;Ordered pair&#8221;,      ↵
 │   &#8220;ext_version&#8221;: &#8220;0.0.1&#8221;,       ↵
 │   &#8220;dist&#8221;: &#8220;pair&#8221;,         ↵
 │   &#8220;version&#8221;: &#8220;0.0.1&#8221;,        ↵
 │   &#8220;date&#8221;: &#8220;2011&#8211;03&#8211;15T16:44:26Z&#8221;,     ↵
 │   &#8220;user&#8221;: &#8220;theory&#8221;,         ↵
 │   &#8220;user_name&#8221;: &#8220;David Wheeler&#8221;      ↵
 │  },             ↵
 │  {             ↵
 │   &#8220;extension&#8221;: &#8220;pg_french_datatypes&#8221;,    ↵
 │   &#8220;abstract&#8221;: &#8220;french-centric data type&#8221;,   ↵
 │   &#8220;ext_version&#8221;: &#8220;0.1.1&#8221;,       ↵
 │   &#8220;dist&#8221;: &#8220;pg_french_datatypes&#8221;,     ↵
 │   &#8220;version&#8221;: &#8220;0.1.1&#8221;,        ↵
 │   &#8220;date&#8221;: &#8220;2011&#8211;01&#8211;30T16:51:16Z&#8221;,     ↵
 │   &#8220;user&#8221;: &#8220;daamien&#8221;,        ↵
 │   &#8220;user_name&#8221;: &#8220;damien clochard&#8221;     ↵
 │  }             ↵
 │ ]              ↵
 │ }               ↵
 │               ↵
 user   │ {               ↵
 │ &#8220;count&#8221;: 256,           ↵
 │ &#8220;prolific&#8221;: [           ↵
 │  {&#8220;nickname&#8221;: &#8220;theory&#8221;, &#8220;dists&#8221;: 3, &#8220;releases&#8221;: 4}, ↵
 │  {&#8220;nickname&#8221;: &#8220;daamien&#8221;, &#8220;dists&#8221;: 1, &#8220;releases&#8221;: 2}, ↵
 │  {&#8220;nickname&#8221;: &#8220;umitanuki&#8221;, &#8220;dists&#8221;: 1, &#8220;releases&#8221;: 1} ↵
 │ ]              ↵
 │ }               ↵
 │               ↵
 tag   │ {               ↵
 │ &#8220;count&#8221;: 212,           ↵
 │ &#8220;popular&#8221;: [           ↵
 │  {&#8220;tag&#8221;: &#8220;data types&#8221;, &#8220;dists&#8221;: 4},     ↵
 │  {&#8220;tag&#8221;: &#8220;key value&#8221;, &#8220;dists&#8221;: 2},     ↵
 │  {&#8220;tag&#8221;: &#8220;france&#8221;, &#8220;dists&#8221;: 1},      ↵
 │  {&#8220;tag&#8221;: &#8220;key value pair&#8221;, &#8220;dists&#8221;: 1}    ↵
 │  ]              ↵
 │ }               ↵
 │               ↵
 summary  │ {               ↵
 │ &#8220;dists&#8221;: 92,           ↵
 │ &#8220;releases&#8221;: 345,          ↵
 │ &#8220;extensions&#8221;: 125,          ↵
 │ &#8220;users&#8221;: 256,           ↵
 │ &#8220;tags&#8221;: 112,           ↵
 │ &#8220;mirrors&#8221;: 8           ↵
 │ }               ↵
 │               ↵</p></dd>
</dl>

<p>Returns a table of all the system stats. The first column, <code>stats_name</code>,
contains the name of the statistics file. The second column contains the
statistics in JSON format.</p>

<h3 id="get_distribution"><code>get_distribution</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN dist TERM</dd>
</dl>

<ul>
<li> IN version SEMVER</li>
</ul>

<dl>
<dt>Returns</dt>
<dd>TABLE (
template TEXT,
subject TEXT,
json TEXT
)</dd>
</dl>

<p>Returns all of the metadata updates to be stored for a given distribution. The
output is the same as for <code>add_distribution()</code>, but the distribution must
already exist in the database. Useful for reindexing a distribution or
re-generating metadata files. If the distribution or its version do not exist,
no rows will be returned.</p>

<h3 id="check_dist_version"><code>check_dist_version</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN dist TERM</dd>
</dl>

<ul>
<li> IN version SEMVER</li>
</ul>

<dl>
<dt>Returns</dt>
<dd><p>VOID</p>

<h2 id="selectcheck_dist_versionpair1.2.0check_dist_version">SELECT check_dist_version(&#8216;pair&#8217;, &#8216;1.2.0&#8217;);
check_dist_version</h2></dd>
</dl>

<p>Checks to see if a distribution name and version is allowed to be created or
updated. Returns no value if the version is allowed, and throws an exception if
it is not. A new version of a distribution can be created or updated if any of
the following rules apply to the distribution:</p>

<ul>
<li>No other version exists</li>
<li>The new version is greater than or equal to all existing versions (x.y.z)</li>
<li>The new version is greater than or equal to all versions with the same major
and minor parts (x.y)</li>
<li>The new version is greater than or equal to all versions with the same major
parts (x)</li>
</ul>

<p>The first case applies if it&#8217;s a new distribution name.</p>

<p>The second is the usual expected case, where the new version is the highest</p>

<p>The third case applies for updating an existing minor version. For example, if
there are existing versions 1.2.3 and 1.4.2, a new version 1.2.4 would be
allowed, but not 1.2.2 or 1.3.0.</p>

<p>The fourth case applies for updating an existing major version. For example, if
there are existing versions 1.2.6 and 2.0.4, a new version 1.3.0 would be
allowed, but not 0.10.0.</p>

<h3 id="add_distribution"><code>add_distribution</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN nick LABEL</dd>
</dl>

<ul>
<li> IN sha1 TEXT</li>
<li> IN meta TEXT</li>
</ul>

<dl>
<dt>Returns</dt>
<dd><p>TABLE (
template TEXT,
subject TEXT,
json TEXT
)</p>

<p>% SELECT * FROM add_distribution(&#8216;theory&#8217;, &#8216;ebf381e2e1e5767fb068d1c4423a9d9f122c2dc6&#8217;, &#8216;{
&#8220;name&#8221;: &#8220;pair&#8221;,
&#8220;version&#8221;: &#8220;0.0.01&#8221;,
&#8220;license&#8221;: &#8220;postgresql&#8221;,
&#8220;maintainer&#8221;: &#8220;theory&#8221;,
&#8220;abstract&#8221;: &#8220;Ordered pair&#8221;,
&#8220;tags&#8221;: [&#8220;ordered pair&#8221;, &#8220;key value&#8221;],
&#8220;provides&#8221;: {
&#8220;pair&#8221;: {
&#8220;file&#8221;: &#8220;pair.sql.in&#8221;,
&#8220;version&#8221;: &#8220;0.02.02&#8221;,
&#8220;abstract&#8221;: &#8220;A key/value data type&#8221;
},
&#8220;trip&#8221;: {
&#8220;file&#8221;: &#8220;trip.sql.in&#8221;,
&#8220;version&#8221;: &#8220;0.02.01&#8221;,
&#8220;abstract&#8221;: &#8220;A triple data type&#8221;
}
},
&#8220;release_status&#8221;: &#8220;testing&#8221;
}&#8217;);</p>

<p> template │ subject │         json<br />
───────────┼──────────────┼──────────────────────────────────────────────────────────────────────
 meta  │ pair   │ {                 ↵
 │    │ &#8220;name&#8221;: &#8220;pair&#8221;,             ↵
 │    │ &#8220;abstract&#8221;: &#8220;Ordered pair&#8221;,          ↵
 │    │ &#8220;version&#8221;: &#8220;0.0.1&#8221;,            ↵
 │    │ &#8220;maintainer&#8221;: &#8220;theory&#8221;,           ↵
 │    │ &#8220;date&#8221;: &#8220;2011&#8211;03&#8211;15T16:44:26Z&#8221;,         ↵
 │    │ &#8220;release_status&#8221;: &#8220;testing&#8221;,          ↵
 │    │ &#8220;user&#8221;: &#8220;theory&#8221;,            ↵
 │    │ &#8220;sha1&#8221;: &#8220;ebf381e2e1e5767fb068d1c4423a9d9f122c2dc6&#8221;,    ↵
 │    │ &#8220;license&#8221;: &#8220;postgresql&#8221;,           ↵
 │    │ &#8220;provides&#8221;: {             ↵
 │    │  &#8220;pair&#8221;: {              ↵
 │    │   &#8220;file&#8221;: &#8220;pair.sql.in&#8221;,          ↵
 │    │   &#8220;version&#8221;: &#8220;0.2.2&#8221;,          ↵
 │    │   &#8220;abstract&#8221;: &#8220;A key/value data type&#8221;      ↵
 │    │  },               ↵
 │    │  &#8220;trip&#8221;: {              ↵
 │    │   &#8220;file&#8221;: &#8220;trip.sql.in&#8221;,          ↵
 │    │   &#8220;version&#8221;: &#8220;0.2.1&#8221;           ↵
 │    │   &#8220;abstract&#8221;: &#8220;A triple data type&#8221;       ↵
 │    │  }                ↵
 │    │ },                ↵
 │    │ &#8220;tags&#8221;: [&#8220;ordered pair&#8221;, &#8220;key value&#8221;]       ↵
 │    │ }                 ↵
 │    │
 dist  │ pair   │ {                 ↵
 │    │ &#8220;name&#8221;: &#8220;pair&#8221;,             ↵
 │    │ &#8220;releases&#8221;: {             ↵
 │    │  &#8220;testing&#8221;: [&#8220;0.0.1&#8221;]           ↵
 │    │ }                ↵
 │    │ }                 ↵
 │    │
 extension │ pair   │ {                 ↵
 │    │ &#8220;extension&#8221;: &#8220;pair&#8221;,            ↵
 │    │ &#8220;latest&#8221;: &#8220;testing&#8221;,            ↵
 │    │ &#8220;testing&#8221;: { &#8220;dist&#8221;: &#8220;pair&#8221;, &#8220;version&#8221;: &#8220;0.0.1&#8221; },    ↵
 │    │ &#8220;versions&#8221;: {             ↵
 │    │  &#8220;0.2.2&#8221;: [             ↵
 │    │   { &#8220;dist&#8221;: &#8220;pair&#8221;, &#8220;version&#8221;: &#8220;0.0.1&#8221;, &#8220;status&#8221;: &#8220;testing&#8221; }↵
 │    │  ]                ↵
 │    │ }                ↵
 │    │ }                 ↵
 │    │
 extension │ trip   │ {                 ↵
 │    │ &#8220;extension&#8221;: &#8220;trip&#8221;,            ↵
 │    │ &#8220;latest&#8221;: &#8220;testing&#8221;,            ↵
 │    │ &#8220;testing&#8221;: { &#8220;dist&#8221;: &#8220;pair&#8221;, &#8220;version&#8221;: &#8220;0.0.1&#8221; },    ↵
 │    │ &#8220;versions&#8221;: {             ↵
 │    │  &#8220;0.2.1&#8221;: [             ↵
 │    │   { &#8220;dist&#8221;: &#8220;pair&#8221;, &#8220;version&#8221;: &#8220;0.0.1&#8221;, &#8220;status&#8221;: &#8220;testing&#8221; }↵
 │    │  ]                ↵
 │    │ }                ↵
 │    │ }                 ↵
 │    │
 user  │ theory  │ {                 ↵
 │    │ &#8220;nickname&#8221;: &#8220;theory&#8221;,           ↵
 │    │ &#8220;name&#8221;: &#8220;&#8221;,              ↵
 │    │ &#8220;email&#8221;: &#8220;theory@pgxn.org&#8221;,          ↵
 │    │ &#8220;releases&#8221;: {             ↵
 │    │  &#8220;pair&#8221;: {              ↵
 │    │   &#8220;testing&#8221;: [&#8220;0.0.1&#8221;]          ↵
 │    │  }                ↵
 │    │ }                ↵
 │    │ }                 ↵
 │    │
 tag  │ ordered pair │ {                 ↵
 │    │ &#8220;tag&#8221;: &#8220;ordered pair&#8221;,           ↵
 │    │ &#8220;releases&#8221;: {             ↵
 │    │  &#8220;pair&#8221;: {              ↵
 │    │   &#8220;testing&#8221;: [ &#8220;0.0.1&#8221; ]          ↵
 │    │  }                ↵
 │    │ }                ↵
 │    │ }                 ↵
 │    │
 tag  │ key value │ {                 ↵
 │    │ &#8220;tag&#8221;: &#8220;key value&#8221;,            ↵
 │    │ &#8220;releases&#8221;: {             ↵
 │    │  &#8220;pair&#8221;: {              ↵
 │    │   &#8220;testing&#8221;: [ &#8220;0.0.1&#8221; ]          ↵
 │    │  }                ↵
 │    │ }                ↵
 │    │ }                 ↵
 │    │                  ↵
 stats  | dist   | {                 ↵
 │    │ &#8220;count&#8221;: 92,              ↵
 │    │ &#8220;releases&#8221;: 345,             ↵
 │    │ &#8220;recent&#8221;: [              ↵
 │    │  {                ↵
 │    │   &#8220;dist&#8221;: &#8220;pair&#8221;,           ↵
 │    │   &#8220;version&#8221;: &#8220;0.0.1&#8221;,          ↵
 │    │   &#8220;abstract&#8221;: &#8220;Ordered pair&#8221;,        ↵
 │    │   &#8220;date&#8221;: &#8220;2011&#8211;03&#8211;15T16:44:26Z&#8221;,       ↵
 │    │   &#8220;user&#8221;: &#8220;theory&#8221;,           ↵
 │    │   &#8220;user_name&#8221;: &#8220;David Wheeler&#8221;        ↵
 │    │  },               ↵
 │    │  {                ↵
 │    │   &#8220;dist&#8221;: &#8220;pg_french_datatypes&#8221;,       ↵
 │    │   &#8220;version&#8221;: &#8220;0.1.1&#8221;,          ↵
 │    │   &#8220;abstract&#8221;: &#8220;french-centric data type&#8221;,     ↵
 │    │   &#8220;date&#8221;: &#8220;2011&#8211;01&#8211;30T16:51:16Z&#8221;,       ↵
 │    │   &#8220;user&#8221;: &#8220;daamien&#8221;,          ↵
 │    │   &#8220;user_name&#8221;: &#8220;damien clochard&#8221;       ↵
 │    │  }                ↵
 │    │ ]                ↵
 │    │ }                 ↵
 stats  │ extension │                  ↵
 │    │ {                 ↵
 │    │ &#8220;count&#8221;: 125,             ↵
 │    │ &#8220;recent&#8221;: [              ↵
 │    │  {                ↵
 │    │   &#8220;extension&#8221;: &#8220;pair&#8221;,          ↵
 │    │   &#8220;abstract&#8221;: &#8220;Ordered pair&#8221;,        ↵
 │    │   &#8220;ext_version&#8221;: &#8220;0.0.1&#8221;,         ↵
 │    │   &#8220;dist&#8221;: &#8220;pair&#8221;,           ↵
 │    │   &#8220;version&#8221;: &#8220;0.0.1&#8221;,          ↵
 │    │   &#8220;date&#8221;: &#8220;2011&#8211;03&#8211;15T16:44:26Z&#8221;,       ↵
 │    │   &#8220;user&#8221;: &#8220;theory&#8221;,           ↵
 │    │   &#8220;user_name&#8221;: &#8220;David Wheeler&#8221;        ↵
 │    │  },               ↵
 │    │  {                ↵
 │    │   &#8220;extension&#8221;: &#8220;pg_french_datatypes&#8221;,      ↵
 │    │   &#8220;abstract&#8221;: &#8220;french-centric data type&#8221;,     ↵
 │    │   &#8220;ext_version&#8221;: &#8220;0.1.1&#8221;,         ↵
 │    │   &#8220;dist&#8221;: &#8220;pg_french_datatypes&#8221;,        ↵
 │    │   &#8220;version&#8221;: &#8220;0.1.1&#8221;,          ↵
 │    │   &#8220;date&#8221;: &#8220;2011&#8211;01&#8211;30T16:51:16Z&#8221;,       ↵
 │    │   &#8220;user&#8221;: &#8220;daamien&#8221;,           ↵
 │    │   &#8220;user_name&#8221;: &#8220;damien clochard&#8221;        ↵
 │    │  }                ↵
 │    │ ]                ↵
 │    │ }                 ↵
 │    │                  ↵
 stats  │ user   │ {                 ↵
 │    │ &#8220;count&#8221;: 256,             ↵
 │    │ &#8220;prolific&#8221;: [             ↵
 │    │  {&#8220;nickname&#8221;: &#8220;theory&#8221;, &#8220;dists&#8221;: 3, &#8220;releases&#8221;: 4},   ↵
 │    │  {&#8220;nickname&#8221;: &#8220;daamien&#8221;, &#8220;dists&#8221;: 1, &#8220;releases&#8221;: 2},   ↵
 │    │  {&#8220;nickname&#8221;: &#8220;umitanuki&#8221;, &#8220;dists&#8221;: 1, &#8220;releases&#8221;: 1}   ↵
 │    │ ]                ↵
 │    │ }                 ↵
 │    │                  ↵
 stats  │ tag   │ {                 ↵
 │    │ &#8220;count&#8221;: 212,             ↵
 │    │ &#8220;popular&#8221;: [              ↵
 │    │  {&#8220;tag&#8221;: &#8220;data types&#8221;, &#8220;dists&#8221;: 4},       ↵
 │    │  {&#8220;tag&#8221;: &#8220;key value&#8221;, &#8220;dists&#8221;: 2},        ↵
 │    │  {&#8220;tag&#8221;: &#8220;france&#8221;, &#8220;dists&#8221;: 1},        ↵
 │    │  {&#8220;tag&#8221;: &#8220;key value pair&#8221;, &#8220;dists&#8221;: 1}       ↵
 │    │  ]                ↵
 │    │ }                 ↵
 │    │                  ↵
 stats  │ summary  │ {                 ↵
 │    │ &#8220;dists&#8221;: 92,              ↵
 │    │ &#8220;releases&#8221;: 345,             ↵
 │    │ &#8220;extensions&#8221;: 125,            ↵
 │    │ &#8220;users&#8221;: 256,             ↵
 │    │ &#8220;tags&#8221;: 112,              ↵
 │    │ &#8220;mirrors&#8221;: 8              ↵
 │    │ }                 ↵
 │    │                  ↵</p></dd>
</dl>

<p>Creates a new distribution, returning all of the JSON that needs to be written
to the mirror in order for the distribution to be indexed. The nickname of the
uploading user must be passed as the first argument. The SHA1 of the
distribution file must be passed as the second argument. All other metadata is
parsed from the JSON string, which should contain the complete contents of the
distribution&#8217;s <code>META.json</code> file. The required keys in the JSON metadata are:</p>

<dl>
<dt>name</dt>
<dd>The name of the extension.</dd>

<dt>version</dt>
<dd>The extension version string. Will be normalized by <code>clean_semver()</code>.</dd>

<dt>license</dt>
<dd>The license or licenses.</dd>

<dt>maintainer</dt>
<dd>The distribution maintainer or maintainers.</dd>

<dt>abstract</dt>
<dd>Short description of the distribution.</dd>
</dl>

<p>See the <a href="https://pgxn.org/spec/">PGXN Meta Spec</a>
for the complete list of specified keys.</p>

<p>With this data, <code>add_distribution()</code> does the following things:</p>

<ul>
<li><p>Parses the JSON string and validates that all required keys are present.
Throws an exception if they&#8217;re not.</p></li>
<li><p>Creates a new metadata structure and stores all the required and many of the
optional meta spec keys, as well as the SHA1 of the distribution file, the
release date, and the user&#8217;s nickname.</p></li>
<li><p>Normalizes all of the version numbers found in the metadata into compliant
semantic version strings. See
<a href="https://metacpan.org/pod/distribution/SemVer/lib/SemVer.pm#normal"><code>SemVer-&gt;normal</code></a>
for details on how non-compliant version strings are converted. Versions
that cannot be normalized will trigger an exception.</p></li>
<li><p>Specifies that the provided extension is the same as the distribution name
and version if no &#8220;provides&#8221; metadata is present in the distribution
metadata.</p></li>
<li><p>Validates that the uploading user is owner or co-owner of all provided
extensions. If no one is listed as owner of one or more included extensions,
the user will be assigned ownership. If the user is not owner or co-owner of
any included extensions, an exception will be thrown.</p></li>
<li><p>Validates that the release version is greater than in any previous release,
and that all extension versions are greater than or equal to versions in any
previous releases.</p></li>
<li><p>Inserts the distribution data into the <code>distributions</code> table.</p></li>
<li><p>Inserts records for all included extensions into the
<code>distribution_extensions</code> table.</p></li>
<li><p>Inserts records for all associated tags into the <code>distribution_tags</code> table.</p></li>
</ul>

<p>Once all this work is done, <code>add_distribution()</code> returns a relation with the
following columns:</p>

<dl>
<dt>template</dt>
<dd>Name of a mirror URI template.</dd>

<dt>subject</dt>
<dd>The subject of the metadata to be written, such as the name of a
distribution, extension, user, tag, or statistics.</dd>

<dt>json</dt>
<dd>The JSON-formatted metadata for the subject, which the application should
write to the fie specified by the template.</dd>
</dl>

<h3 id="update_distribution"><code>update_distribution</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN nick LABEL</dd>
</dl>

<ul>
<li> IN sha1 TEXT</li>
<li> IN meta TEXT</li>
</ul>

<dl>
<dt>Returns</dt>
<dd>TABLE (
template TEXT,
subject TEXT,
json TEXT
)</dd>
</dl>

<p>Exactly like <code>add_distribution()</code>, with the same arguments and rules, but
updates an existing distribution, rather than creating a new one. This may be
useful if the format of the generated <code>META.json</code> file changes: just call this
method for all existing distributions to have then reindexed with the new
format.</p>

<p>Note that, for all included extensions, <code>nick</code> must have ownership or no one
must, in which case the user will be given ownership. This might be an issue
when re-indexing a distribution containing extensions that the user owned at
the time the distribution was released, but no longer does. In that case,
you&#8217;ll probably need to grant the user temporary co-ownership of all
extensions, re-index, and then revoke.</p>

<h3 id="insert_user"><code>insert_user</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN nickname LABEL</dd>
</dl>

<ul>
<li> IN password TEXT</li>
<li> IN full_name TEXT DEFAULT ''</li>
<li> IN email EMAIL DEFAULT NULL</li>
<li> IN uri URI DEFAULT NULL</li>
<li> IN twitter CITEXT DEFAULT NULL</li>
<li> IN why TEXT DEFAULT NULL</li>
</ul>

<dl>
<dt>Returns</dt>
<dd><p>BOOLEAN</p>

<p>% SELECT insert_user(
nickname := &#8216;theory&#8217;,
password := &#8216;***&#8217;,
full_name := &#8216;David Wheeler&#8217;,
email  := &#8216;theory@pgxn.org&#8217;,
uri  := &#8216;https://justatheory.com/&#8217;,
twitter := &#8216;theory&#8217;,
why  := &#8216;Because I’m a bitchin’ Pg developer, yo.&#8217;
);
 insert_user
─────────────
 t</p></dd>
</dl>

<p>Inserts a new user into the database. The nickname must not already exist or
an exception will be thrown. The password must be at least four characters
long or an exception will be thrown. The status will be set to &#8220;new&#8221; and the
<code>set_by</code> set to the new user&#8217;s nickname. The other parameters are:</p>

<dl>
<dt>full_name</dt>
<dd>The full name of the user.</dd>

<dt>email</dt>
<dd>The email address of the user. Must be a valid email address as verified by
<a href="https://metacpan.org/pod/Email::Valid">Email::Valid</a>.</dd>

<dt>uri</dt>
<dd>Optional URI for the user. Should be a valid URI as verified by
<a href="https://metacpan.org/pod/Data::Validate::URI">Data::Validate::URI</a>.</dd>

<dt>twitter</dt>
<dd>Optional Twitter username. Case-insensitive. A leading &#8220;@&#8221; will be removed.</dd>

<dt>why</dt>
<dd>Optional text from the user explaining why she should be allowed access.</dd>
</dl>

<p>Returns true if the user was inserted, and false if not.</p>

<h3 id="change_password"><code>change_password</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN nickname LABEL</dd>
</dl>

<ul>
<li> IN oldpass TEXT</li>
<li> IN newpass TEXT</li>
</ul>

<dl>
<dt>Returns</dt>
<dd><p>BOOLEAN</p>

<p>% SELECT change_password(&#8216;strongrrl&#8217;, &#8216;****&#8217;, &#8216;whatever&#8217;);
 change_password
─────────────────
 t</p></dd>
</dl>

<p>Changes a user&#8217;s password. The user must be active, and the old password must
match the existing password for the nickname or the password will not be set.
The password must be at least four charcters long or an exception will be
thrown. Returns true if the password was changed and false if it was not.</p>

<h3 id="clear_password"><code>clear_password</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN setter LABEL</dd>
</dl>

<ul>
<li> IN nickname LABEL</li>
<li> IN reset_span INTERVAL</li>
</ul>

<dl>
<dt>Returns</dt>
<dd><p>TEXT</p>

<p>% SELECT clear_password(&#8216;theory&#8217;, &#8216;strongrrl&#8217;, &#8216;1 week&#8217;);
 clear_password
────────────────────────────
 {1bhAo,strongrrl@pgxn.org}</p></dd>
</dl>

<p>Clears the password for the specified nickname and returns a password reset
token that&#8217;s good for the specified reset span. The <code>setter</code> must be an admin;
an exception will be thrown if it is not. The user must be active. The return
value is a two-element array. The first value is the token, and the second the
email address of the user. The token will be set to expire 1 day from creation.
Returns <code>NULL</code> if the token cannot be created (because no user exists for the
specified nickname or the user is not ative).</p>

<h3 id="update_user"><code>update_user</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN nickname LABEL</dd>
</dl>

<ul>
<li> IN full_name TEXT DEFAULT NULL</li>
<li> IN email EMAIL DEFAULT NULL</li>
<li> IN uri URI DEFAULT NULL</li>
<li> IN twitter CITEXT DEFAULT NULL</li>
</ul>

<dl>
<dt>Returns</dt>
<dd><p>BOOLEAN</p>

<p>% SELECT update_user(
nickname := &#8216;theory&#8217;,
full_name := &#8216;David E. Wheeler&#8217;,
email  := &#8216;justatheory@pgxn.org&#8217;,
uri  := &#8216;https://www.justatheory.com/&#8217;,
twitter :- &#8216;theory&#8217;
);
 update_user
─────────────
 t</p></dd>
</dl>

<p>Update the specified user. The user must be active. The nickname cannot be
changed. The password can only be changed via <code>change_password()</code> or
<code>reset_password()</code>. Pass other attributes as:</p>

<dl>
<dt>full_name</dt>
<dd>The full name of the user.</dd>

<dt>email</dt>
<dd>The email address of the user. Must be a valid email address as verified by
<a href="https://metacpan.org/pod/Email::Valid">Email::Valid</a>.</dd>

<dt>uri</dt>
<dd>Optional URI for the user. Should be a valid URI as verified by
<a href="https://metacpan.org/pod/Data::Validate::URI">Data::Validate::URI</a>.</dd>

<dt>twitter</dt>
<dd>Optional Twitter username. A leading &#8220;@&#8221; wil be removed.</dd>
</dl>

<p>Returns true if the user was updated, and false if not.</p>

<h3 id="log_visit"><code>log_visit</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN nickname LABEL</dd>

<dt>Returns</dt>
<dd><p>BOOLEAN</p>

<p>% SELECT log_visit(&#8216;theory&#8217;);
 log_visit
───────────
 t</p></dd>
</dl>

<p>Log the visit for the specified user. At this point, that just means that
<code>users.visited_at</code> gets set to the current time.</p>

<h3 id="set_user_status"><code>set_user_status</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN setter LABEL</dd>
</dl>

<ul>
<li> IN nickname LABEL</li>
<li> IN status STATUS</li>
</ul>

<dl>
<dt>Returns</dt>
<dd><p>BOOLEAN</p>

<p>% SELECT set_user_status(&#8216;admin&#8217;, &#8216;strongrrl&#8217;, &#8216;active&#8217;);
 set_user_status
─────────────────
 t</p></dd>
</dl>

<p>Sets a user&#8217;s status. The status may be one of &#8220;active&#8221;, &#8220;inactive&#8221;, or
&#8220;deleted&#8221;. The nickname of the user who sets the status must be passed as the
first argument, and that user must be an administrator or an exception will be
thrown. That nickname will be stored in the <code>set_by</code> column. Users cannot
change their own status; if <code>setter</code> and <code>nick</code> are the same, an exception
will be thrown. Returns true if the status was set, and false if not. If the
status is already set to the specified value, the record will not be updated
and <code>false</code> will be returned.</p>

<h3 id="set_user_admin"><code>set_user_admin</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN setter LABEL</dd>
</dl>

<ul>
<li> IN nickname LABEL</li>
<li> IN set_to BOOLEAN</li>
</ul>

<dl>
<dt>Returns</dt>
<dd><p>BOOLEAN</p>

<p>% select set_user_admin(&#8216;admin&#8217;, &#8216;strongrrl&#8217;, true);
 set_user_admin
────────────────
 t</p></dd>
</dl>

<p>Sets a user&#8217;s administrator flag. The nickname of the user who does so must be
passed as the first argument, and that user must be an administrator.
Administrators may set their own administrator flags to <code>false</code>. If the
administrator flag is already set to the specified value, the record will not
be updated and <code>false</code> will be returned.</p>

<h3 id="authenticate_user"><code>authenticate_user</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN nickname CITEXT</dd>
</dl>

<ul>
<li> IN password TEXT</li>
</ul>

<dl>
<dt>Returns</dt>
<dd><p>BOOLEAN</p>

<p>% select authenticate_user(&#8216;admin&#8217;, &#8216;*****&#8217;);
 authenticate_user
────────────────
 t</p></dd>
</dl>

<p>Returns true if the user with the specified nickname exists, is active, and
the password matches. Also updates the value of the <code>visited_at</code> column for
the user to the current timestamp. Returns false if the nickname and password
don&#8217;t match or the user is not active.</p>

<h3 id="reset_password"><code>reset_password</code></h3>

<dl>
<dt>Parameters</dt>
<dd>* IN tok TEXT</dd>
</dl>

<ul>
<li> IN pass TEXT</li>
</ul>

<dl>
<dt>Returns</dt>
<dd><p>BOOLEAN</p>

<p>% SELECT reset_password(&#8216;G8Gxz&#8217;, &#8216;whatever&#8217;);
 reset_password
────────────────
 t</p></dd>
</dl>

<p>Pass in a token and a new password to reset a user password. The token must
exist and must not have expired and the associated user must be active. The
password must be at least four characters long or an exception will be thrown.
Returns <code>true</code> on success and <code>false</code> on failure.</p>

PGXN Manager Database API
=========================

This is the documentation of the PGXN database functions available to the "pgxn" user, which is the database user as which the app will connect to the database. It's generated using [`gendoc`](http://github.com/theory/pgxn-manager/blob/master/bin/gendoc), a simple SQL file parser that looks for function declarations and embedded [MultiMarkdown](http://fletcherpenney.net/multimarkdown/users_guide/multimarkdown_syntax_guide/). It is then run through `MultiMarkdown.pl` to generate HTML for this page. (Alas, the [GitHub markup library](http://github.com/github/markup) does not (yet) support MultiMarkdown).

<h2 id="contents">Contents</h2>

<ul>
<li>public
<ul><li><a href="#is_timezone"><code>is_timezone</code></a></li>
<li><a href="#is_uri"><code>is_uri</code></a></li>
<li><a href="#clean_semver"><code>clean_semver</code></a></li>
<li><a href="#semver_ne"><code>semver_ne</code></a></li>
<li><a href="#semver_le"><code>semver_le</code></a></li>
<li><a href="#semver_ge"><code>semver_ge</code></a></li>
<li><a href="#semver_larger"><code>semver_larger</code></a></li>
<li><a href="#insert_user"><code>insert_user</code></a></li>
<li><a href="#change_password"><code>change_password</code></a></li>
<li><a href="#update_user"><code>update_user</code></a></li>
<li><a href="#log_visit"><code>log_visit</code></a></li>
<li><a href="#set_user_status"><code>set_user_status</code></a></li>
<li><a href="#set_user_admin"><code>set_user_admin</code></a></li>
<li><a href="#authenticate_user"><code>authenticate_user</code></a></li>
<li><a href="#rand_str_of_len"><code>rand_str_of_len</code></a></li>
<li><a href="#forgot_password"><code>forgot_password</code></a></li>
<li><a href="#reset_password"><code>reset_password</code></a></li>
<li><a href="#json_key"><code>json_key</code></a></li>
<li><a href="#json_value"><code>json_value</code></a></li>
<li><a href="#is_admin_or_owns"><code>is_admin_or_owns</code></a></li>
<li><a href="#revoke_coownership"><code>revoke_coownership</code></a></li>
<li><a href="#transfer_ownership"><code>transfer_ownership</code></a></li>
<li><a href="#is_admin"><code>is_admin</code></a></li>
<li><a href="#insert_mirror"><code>insert_mirror</code></a></li>
<li><a href="#delete_mirror"><code>delete_mirror</code></a></li>
<li><a href="#munge_email"><code>munge_email</code></a></li>
<li><a href="#get_mirrors_json"><code>get_mirrors_json</code></a></li>
<li><a href="#by_extension_json"><code>by_extension_json</code></a></li>
<li><a href="#by_dist_json"><code>by_dist_json</code></a></li>
<li><a href="#by_tag_json"><code>by_tag_json</code></a></li>
<li><a href="#by_owner_json"><code>by_owner_json</code></a></li>
<li><a href="#setup_meta"><code>setup_meta</code></a></li>
<li><a href="#add_distribution"><code>add_distribution</code></a></li>
<li><a href="#_test_set_admin"><code>_test_set_admin</code></a></li></ul></li>
</ul>

<h2 id="public">public</h2>

<h3 id="insert_user"><code>insert_user</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN nickname LABEL</li>
<li>IN password TEXT</li>
<li>IN full_name TEXT DEFAULT ''</li>
<li>IN email EMAIL DEFAULT NULL</li>
<li>IN uri URI DEFAULT NULL</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>BOOLEAN</p>
</dd>

</dl>

<pre><code>% SELECT insert_user(
    nickname  := 'theory',
    password  := '***',
    full_name := 'David Wheeler',
    email     := 'theory@pgxn.org',
    uri       := 'http://justatheory.com/'
);
 insert_user 
─────────────
 t</code></pre>

<p>Inserts a new user into the database. The nickname must not already exist or
an exception will be thrown. The password must be at least four characters
long or an exception will be thrown. The status will be set to "new" and the
<code>set_by</code> set to the new user's nickname. The other parameters are:</p>

<dl>
<dt>full_name</dt>
<dd>
<p>The full name of the user.</p>
</dd>

<dt>email</dt>
<dd>
<p>The email address of the user. Must be a valid email address as verified by
<a href="http://search.cpan.org/perldoc?Email::Valid">Email::Valid</a>.</p>
</dd>

<dt>uri</dt>
<dd>
<p>Optional URI for the user. Should be a valid URI as verified by
<a href="http://search.cpan.org/perldoc?Data::Validate::URI">Data::Validate::URI</a>.</p>
</dd>

</dl>

<p>Returns true if the user was inserted, and false if not.</p>

<h3 id="change_password"><code>change_password</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN nickname LABEL</li>
<li>IN oldpass TEXT</li>
<li>IN newpass TEXT</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>BOOLEAN</p>
</dd>

</dl>

<pre><code>% SELECT change_password('strongrrl', '****', 'whatever');
 change_password 
─────────────────
 t</code></pre>

<p>Changes a user's password. The user must be active, and the old password must
match the existing password for the nickname or the password will not be set.
The password must be at least four charcters long or an exception will be
thrown. Returns true if the password was changed and false if it was not.</p>

<h3 id="update_user"><code>update_user</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN nickname LABEL</li>
<li>IN full_name TEXT DEFAULT NULL</li>
<li>IN email EMAIL DEFAULT NULL</li>
<li>IN uri URI DEFAULT NULL</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>BOOLEAN</p>
</dd>

</dl>

<pre><code>% SELECT update_user(
    nickname  := 'theory',
    full_name := 'David E. Wheeler',
    email     := 'justatheory@pgxn.org',
    uri       := 'http://www.justatheory.com/'
);
 update_user 
─────────────
 t</code></pre>

<p>Update the specified user. The user must be active. The nickname cannot be
changed. The password can only be changed via <code>change_password()</code> or
<code>reset_password()</code>. Pass other attributes as:</p>

<dl>
<dt>full_name</dt>
<dd>
<p>The full name of the user.</p>
</dd>

<dt>email</dt>
<dd>
<p>The email address of the user. Must be a valid email address as verified by
<a href="http://search.cpan.org/perldoc?Email::Valid">Email::Valid</a>.</p>
</dd>

<dt>uri</dt>
<dd>
<p>Optional URI for the user. Should be a valid URI as verified by
<a href="http://search.cpan.org/perldoc?Data::Validate::URI">Data::Validate::URI</a>.</p>
</dd>

</dl>

<p>Returns true if the user was updated, and false if not.</p>

<h3 id="log_visit"><code>log_visit</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN nickname LABEL</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>BOOLEAN</p>
</dd>

</dl>

<pre><code>% SELECT log_visit('theory');
 log_visit 
───────────
 t</code></pre>

<p>Log the visit for the specified user. At this point, that just means that
<code>users.visited_at</code> gets set to the current time.</p>

<h3 id="set_user_status"><code>set_user_status</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN setter LABEL</li>
<li>IN nickname LABEL</li>
<li>IN status STATUS</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>BOOLEAN</p>
</dd>

</dl>

<pre><code>% SELECT set_user_status('admin', 'strongrrl', 'active');
 set_user_status 
─────────────────
 t</code></pre>

<p>Sets a user's status. The status may be one of "active", "inactive", or
"deleted". The nickname of the user who sets the status must be passed as the
first argument, and that user must be an administrator or an exception will be
thrown. That nickname will be stored in the <code>set_by</code> column. Users cannot
change their own status; if <code>setter</code> and <code>nick</code> are the same, an exception
will be thrown. Returns true if the status was set, and false if not. If the
status is already set to the specified value, the record will not be updated
and <code>false</code> will be returned.</p>

<h3 id="set_user_admin"><code>set_user_admin</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN setter LABEL</li>
<li>IN nickname LABEL</li>
<li>IN set_to BOOLEAN</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>BOOLEAN</p>
</dd>

</dl>

<pre><code>% select set_user_admin('admin', 'strongrrl', true);
 set_user_admin 
────────────────
 t</code></pre>

<p>Sets a user's administrator flag. The nickname of the user who does so must be
passed as the first argument, and that user must be an administrator.
Administrators may set their own administrator flags to <code>false</code>. If the
administrator flag is already set to the specified value, the record will not
be updated and <code>false</code> will be returned.</p>

<h3 id="authenticate_user"><code>authenticate_user</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN nickname CITEXT</li>
<li>IN password TEXT</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>BOOLEAN</p>
</dd>

</dl>

<pre><code>% select authenticate_user('admin', '*****');
 authenticate_user
────────────────
 t</code></pre>

<p>Returns true if the user with the specified nickname exists, is active, and
the password matches. Otherwise returns false.</p>

<h3 id="rand_str_of_len"><code>rand_str_of_len</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN string_length INTEGER</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>TEXT</p>
</dd>

</dl>

<pre><code>% SELECT rand_str_of_len(12);
 rand_str_of_len 
─────────────────
 i5cvbMF849hp</code></pre>

<p>Returns a random string of ASCII alphanumeric characters of the specified
length. Borrowed <a href="http://www.depesz.com/index.php/2007/06/25/random-text-record-identifiers/">from
Depesz</a>.
Used internally by <code>forgot_password()</code> to generate tokens.</p>

<h3 id="forgot_password"><code>forgot_password</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN nick LABEL</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>TEXT</p>
</dd>

</dl>

<pre><code>% SELECT forgot_password('theory');
       forgot_password        
──────────────────────────────
 {G8Gxz,justatheory@pgxn.org}</code></pre>

<p>Creates a password reset token for the specified nickname. The user must be
active. The return value is a two-element array. The first value is the token,
and the second the email address of the user. The token will be set to expire
1 day from creation. Returns <code>NULL</code> if the token cannot be created (because no
user exists for the specified nickname or the user is not ative).</p>

<h3 id="reset_password"><code>reset_password</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN tok TEXT</li>
<li>IN pass TEXT</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>BOOLEAN</p>
</dd>

</dl>

<pre><code>% SELECT reset_password('G8Gxz', 'whatever');
 reset_password 
────────────────
 t</code></pre>

<p>Pass in a token and a new password to reset a user password. The token must
exist and must not have expired and the associated user must be active. The
password must be at least four characters long or an exception will be thrown.
Returns <code>true</code> on success and <code>false</code> on failure.</p>

<h3 id="json_key"><code>json_key</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN string TEXT</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>TEXT</p>
</dd>

</dl>

<pre><code>% SELECT json_key('foo');
 json_key 
──────────
 "foo"</code></pre>

<p>Like <code>json_string()</code>, this function encodes a text value as a JSON string and
returns the string. The difference is that <code>NULL</code> is treated as illegal
(because it cannot be used as a JSON key) and will thus throw an exception.</p>

<h3 id="json_value"><code>json_value</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN val TEXT</li>
<li>IN def TEXT DEFAULT 'null'</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>TEXT</p>
</dd>

</dl>

<pre><code>% SELECT json_value('foo'), json_value(NULL), json_value(NULL, 'default'),
         json_value(NULL, NULL);
 json_value │ json_value │ json_value │ json_value 
────────────┼────────────┼────────────┼────────────
 "foo"      │ null       │ default    │ </code></pre>

<p>Encodes a text value as a JSON string. If the string is <code>NULL</code>, the second
argument will be used as a fallback. If there is no second argument, it will
fall back to "null".</p>

<h3 id="revoke_coownership"><code>revoke_coownership</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN nick LABEL</li>
<li>IN coowner LABEL</li>
<li>IN exts TEXT[]</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>BOOLEAN</p>
</dd>

</dl>

<pre><code>% SELECT revoke_coownership('theory', 'strongrrl', ARRAY['pair', 'pgtap']);
 revoke_coownership 
────────────────────
 t</code></pre>

<p>Remove co-ownership permission to the specified extensions. The first argument
is the nickname of the user removing co-ownership. Said user must either be
and admin, own <em>all</em> of the specified extensions, or be removing co-ownership
from itself. The second argument is the nickname of the user being for whom
co-ownership is being removed. The third argument is an array of the names of
the extensions from which co-ownership is to be removed.</p>

<h3 id="transfer_ownership"><code>transfer_ownership</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN nick LABEL</li>
<li>IN newowner LABEL</li>
<li>IN exts TEXT[]</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>BOOLEAN</p>
</dd>

</dl>

<pre><code>% SELECT transfer_ownership('theory', 'strongrrl', ARRAY['pair', 'pgtap']);
 transfer_ownership 
────────────────────
 t</code></pre>

<p>Transfer ownership of the specified extensions to a new owner. The first
argument is the nickname of the uesr performing the transfer. Said user must
either be and admin or own <em>all</em> of the specified extensions. The second
argument is the nickname of the user being given ownership. This name must not
be the same name as the owner. The third argument is an array of the names of
the extensions to which ownership is to be transfered.</p>

<h3 id="is_admin"><code>is_admin</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN nick LABEL</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>BOOLEAN</p>
</dd>

</dl>

<pre><code>SELECT is_admin('username');</code></pre>

<p>Returns true if the named user is an admin, and false if not.</p>

<h3 id="insert_mirror"><code>insert_mirror</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN creator LABEL</li>
<li>IN uri URI DEFAULT NULL</li>
<li>IN frequency TEXT DEFAULT NULL</li>
<li>IN location TEXT DEFAULT NULL</li>
<li>IN organization TEXT DEFAULT NULL</li>
<li>IN timezone TIMEZONE DEFAULT NULL</li>
<li>IN contact EMAIL DEFAULT NULL</li>
<li>IN bandwidth TEXT DEFAULT NULL</li>
<li>IN src URI DEFAULT NULL</li>
<li>IN rsync URI DEFAULT NULL</li>
<li>IN notes TEXT DEFAULT NULL</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>BOOLEAN</p>
</dd>

</dl>

<pre><code>% SELECT insert_mirror(
    creator      := 'theory',
    uri          := 'http://kineticode.com/pgxn/',
    frequency    := 'hourly',
    location     := 'Portland, OR, USA',
    bandwidth    := '10MBps',
    organization := 'Kineticode, Inc.',
    timezone     := 'America/Los_Angeles',
    contact      := 'pgxn@kineticode.com',
    src          := 'rsync://master.pgxn.org/pgxn/',
    rsync        := 'rsync://pgxn.kineticode.com/pgxn/',
    notes        := 'This is a note'
);
 insert_mirror 
───────────────
 t
(1 row)</code></pre>

<p>Inserts a mirror. The user specified as the first parameter must be an
administrator or else an exception will be thrown. All arguments are required
except <code>rsync</code> and <code>notes</code>. Returns true on succesful insert and false on
failure (probably impossible, normally an exception will be thrown on
failure).</p>

<h3 id="delete_mirror"><code>delete_mirror</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN deleter LABEL</li>
<li>IN uri URI</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>BOOLEAN</p>
</dd>

</dl>

<pre><code>% SELECT delete_mirror('theory', 'http://kineticode.com/pgxn/');
 delete_mirror 
───────────────
 t</code></pre>

<p>Deletes a mirror. The user specified as the first parameter must be an
administrator or else an exception will be thrown. Returns true if the
specified mirror was deleted and false if not.</p>

<h3 id="munge_email"><code>munge_email</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN email EMAIL</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>TEXT</p>
</dd>

</dl>

<pre><code>% SELECT munge_email('foo@bar.com');
 munge_email 
─────────────
 bar.com|foo</code></pre>

<p>Munges an email address. This is for use in <code>mirrors.json</code>, just to have a bit
of obfuscation. All it does is move the username to the end, separated from
the domain name by a pipe. So "foo@bar.com" becomes "bar.com|foo".</p>

<h3 id="get_mirrors_json"><code>get_mirrors_json</code></h3>

<dl>
<dt>Returns</dt>
<dd>
<p>TEXT</p>
</dd>

</dl>

<pre><code>% SELECT get_mirrors_json();
                get_mirrors_json                 
─────────────────────────────────────────────────
 [                                              ↵
    {                                           ↵
       "uri": "http://example.com/pgxn/",       ↵
       "frequency": "hourly",                   ↵
       "location": "Portland, OR, USA",         ↵
       "organization": "Kineticode, Inc.",      ↵
       "timezone": "America/Los_Angeles",       ↵
       "contact": "example.com|pgxn",           ↵
       "bandwidth": "10MBps",                   ↵
       "src": "rsync://master.pgxn.org/pgxn/"   ↵
    },                                          ↵
    {                                           ↵
       "uri": "http://pgxn.example.net/",       ↵
       "frequency": "daily",                    ↵
       "location": "Portland, OR, USA",         ↵
       "organization": "David E. Wheeler",      ↵
       "timezone": "America/Los_Angeles",       ↵
       "contact": "example.net|pgxn",           ↵
       "bandwidth": "Cable",                    ↵
       "src": "rsync://master.pgxn.org/pgxn/",  ↵
       "rsync": "rsync://master.pgxn.org/pgxn/",↵
       "notes": "These be some notes, yo"       ↵
    }                                           ↵
 ]                                              ↵</code></pre>

<p>Returns the JSON for the <code>mirrors.json</code> file. The format is an array of JSON
objects. All the required fields will be present, and the optional fields
"rsync" and "notes" will be present only if they have values.</p>

<h3 id="by_extension_json"><code>by_extension_json</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN dist TEXT</li>
<li>IN version SEMVER</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>TABLE (
  extension CITEXT,
  json TEXT
)</p>
</dd>

</dl>

<pre><code>% SELECT * FROM by_extension_json('pair', '1.2.0');
 extension │                                 json                                 
───────────┼──────────────────────────────────────────────────────────────────────
 pair      │ {                                                                   ↵
           │    "extension": "pair",                                             ↵
           │    "latest": "testing",                                             ↵
           │    "stable":  { "dist": "pair", "version": "1.0.0" },               ↵
           │    "testing":  { "dist": "pair", "version": "1.2.0" },              ↵
           │    "distributions": {                                               ↵
           │       "1.2.0": [                                                    ↵
           │          { "dist": "pair", "version": "1.2.0", "status": "testing" }↵
           │       ],                                                            ↵
           │       "1.0.0": [                                                    ↵
           │          { "dist": "pair", "version": "1.0.0" }                     ↵
           │       ],                                                            ↵
           │       "0.2.2": [                                                    ↵
           │          { "dist": "pair", "version": "0.0.1", "status": "testing" }↵
           │       ]                                                             ↵
           │    }                                                                ↵
           │ }                                                                   ↵
           │ 
 trip      │ {                                                                   ↵
           │    "extension": "trip",                                             ↵
           │    "latest": "testing",                                             ↵
           │    "stable":  { "dist": "pair", "version": "1.0.0" },               ↵
           │    "testing":  { "dist": "pair", "version": "1.2.0" },              ↵
           │    "distributions": {                                               ↵
           │       "0.9.10": [                                                   ↵
           │          { "dist": "pair", "version": "1.2.0", "status": "testing" }↵
           │       ],                                                            ↵
           │       "0.9.9": [                                                    ↵
           │          { "dist": "pair", "version": "1.0.0" }                     ↵
           │       ],                                                            ↵
           │       "0.2.1": [                                                    ↵
           │          { "dist": "pair", "version": "0.0.1", "status": "testing" }↵
           │       ]                                                             ↵
           │    }                                                                ↵
           │ }                                                                   ↵
           │ </code></pre>

<p>Returns a set of extensions and their JSON metadata for a given distribution
version. In the above example, the "pair" and "trip" extensions are both in
the "pair 1.0.0" distribution. Each has data indicating its latest stable,
testing, and unstable versions (as appropriate) and the distribution details
for every released version in descending by extension version number.</p>

<h3 id="by_dist_json"><code>by_dist_json</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN dist TEXT</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>TEXT</p>
</dd>

</dl>

<pre><code>% SELECT * FROM by_dist_json('pair');
              by_dist_json               
─────────────────────────────────────────
 {                                      ↵
    "name": "pair",                     ↵
    "releases": {                       ↵
       "stable": ["1.0.0"],             ↵
       "testing": ["1.2.0", "0.0.1"]    ↵
    }                                   ↵
 }                                      ↵</code></pre>

<p>Returns a JSON string describing a distribution, including all of its released
versions.</p>

<h3 id="by_tag_json"><code>by_tag_json</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN dist TEXT</li>
<li>IN version SEMVER</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>TABLE (
  tag CITEXT,
  json TEXT
)</p>
</dd>

</dl>

<pre><code>% SELECT * FROM by_tag_json('pgtap', '0.0.1');
   tag   │                  json                  
─────────┼────────────────────────────────────────
 schema  │ {                                     ↵
         │    "tag": "schema",                   ↵
         │    "releases": {                      ↵
         │       "pair": {                       ↵
         │          "stable": ["1.0.0"],         ↵
         │          "testing": ["1.2.0", "0.0.1"]↵
         │       },                              ↵
         │       "pgtap": {                      ↵
         │          "testing": ["0.0.1"]         ↵
         │       }                               ↵
         │    }                                  ↵
         │ }                                     ↵
         │ 
 testing │ {                                     ↵
         │    "tag": "testing",                  ↵
         │    "releases": {                      ↵
         │       "pgtap": {                      ↵
         │          "testing": ["0.0.1"]         ↵
         │       }                               ↵
         │    }                                  ↵
         │ }                                     ↵
         │ </code></pre>

<p>For a given distribution and version, returns a set of tags and the JSON to
describe them. In this example, pgtap 0.0.1 has two tags. The tag "testing" is
only associated with pgtap 0.0.1. The tag "schema", on the other hand, is
associcated with three versions of the "pair" distribution, as well.</p>

<h3 id="by_owner_json"><code>by_owner_json</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN owner LABEL</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>TEXT</p>
</dd>

</dl>

<pre><code>% SELECT by_owner_json('theory');
              by_owner_json               
──────────────────────────────────────────
 {                                       ↵
    "nickname": "theory",                ↵
    "name": "David E. Wheeler",          ↵
    "email": "justatheory@pgxn.org",     ↵
    "uri": "http://www.justatheory.com/",↵
    "releases": {                        ↵
       "pair": {                         ↵
          "stable": ["1.0.0"],           ↵
          "testing": ["0.0.1"]           ↵
       },                                ↵
       "pgtap": {                        ↵
          "testing": ["0.0.1"]           ↵
       }                                 ↵
    }                                    ↵
 }                                       ↵</code></pre>

<p>Returns a JSON string describing the given user, including all of the
distributions the user owns. The included distribution versions are only the
versions owned by the user; if someone else uploaded a different version of
the distribution, that version will not be owned by this user and thus not
included in the JSON.</p>

<h3 id="add_distribution"><code>add_distribution</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN nick LABEL</li>
<li>IN sha1 TEXT</li>
<li>IN meta TEXT</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
<p>TABLE (
  template TEXT,
  subject TEXT,
  json TEXT
)</p>
</dd>

</dl>

<pre><code>% SELECT * FROM add_distribution('theory', 'ebf381e2e1e5767fb068d1c4423a9d9f122c2dc6', '{
    "name": "pair",
    "version": "0.0.01",
    "license": "postgresql",
    "maintainer": "theory",
    "abstract": "Ordered pair",
    "tags": ["ordered pair", "key value"],
    "provides": {
        "pair": { "file": "pair.sql.in", "version": "0.02.02" },
        "trip": { "file": "trip.sql.in", "version": "0.02.01" }
    },
    "release_status": "testing"
}');

   template   │   subject    │                                 json                                 
──────────────┼──────────────┼──────────────────────────────────────────────────────────────────────
 meta         │ pair         │ {                                                                   ↵
              │              │    "name": "pair",                                                  ↵
              │              │    "abstract": "Ordered pair",                                      ↵
              │              │    "version": "0.0.1",                                              ↵
              │              │    "maintainer": "theory",                                          ↵
              │              │    "release_status": "testing",                                     ↵
              │              │    "owner": "theory",                                               ↵
              │              │    "sha1": "ebf381e2e1e5767fb068d1c4423a9d9f122c2dc6",              ↵
              │              │    "license": "postgresql",                                         ↵
              │              │    "provides": {                                                    ↵
              │              │       "pair": {                                                     ↵
              │              │          "file": "pair.sql.in",                                     ↵
              │              │          "version": "0.2.2"                                         ↵
              │              │       },                                                            ↵
              │              │       "trip": {                                                     ↵
              │              │          "file": "trip.sql.in",                                     ↵
              │              │          "version": "0.2.1"                                         ↵
              │              │       }                                                             ↵
              │              │    },                                                               ↵
              │              │    "tags": ["ordered pair", "key value"]                            ↵
              │              │ }                                                                   ↵
              │              │ 
 by-dist      │ pair         │ {                                                                   ↵
              │              │    "name": "pair",                                                  ↵
              │              │    "releases": {                                                    ↵
              │              │       "testing": ["0.0.1"]                                          ↵
              │              │    }                                                                ↵
              │              │ }                                                                   ↵
              │              │ 
 by-extension │ pair         │ {                                                                   ↵
              │              │    "extension": "pair",                                             ↵
              │              │    "latest": "testing",                                             ↵
              │              │    "testing":  { "dist": "pair", "version": "0.0.1" },              ↵
              │              │    "versions": {                                                    ↵
              │              │       "0.2.2": [                                                    ↵
              │              │          { "dist": "pair", "version": "0.0.1", "status": "testing" }↵
              │              │       ]                                                             ↵
              │              │    }                                                                ↵
              │              │ }                                                                   ↵
              │              │ 
 by-extension │ trip         │ {                                                                   ↵
              │              │    "extension": "trip",                                             ↵
              │              │    "latest": "testing",                                             ↵
              │              │    "testing":  { "dist": "pair", "version": "0.0.1" },              ↵
              │              │    "versions": {                                                    ↵
              │              │       "0.2.1": [                                                    ↵
              │              │          { "dist": "pair", "version": "0.0.1", "status": "testing" }↵
              │              │       ]                                                             ↵
              │              │    }                                                                ↵
              │              │ }                                                                   ↵
              │              │ 
 by-owner     │ theory       │ {                                                                   ↵
              │              │    "nickname": "theory",                                            ↵
              │              │    "name": "",                                                      ↵
              │              │    "email": "theory@pgxn.org",                                      ↵
              │              │    "releases": {                                                    ↵
              │              │       "pair": {                                                     ↵
              │              │          "testing": ["0.0.1"]                                       ↵
              │              │       }                                                             ↵
              │              │    }                                                                ↵
              │              │ }                                                                   ↵
              │              │ 
 by-tag       │ ordered pair │ {                                                                   ↵
              │              │    "tag": "ordered pair",                                           ↵
              │              │    "releases": {                                                    ↵
              │              │       "pair": {                                                     ↵
              │              │          "testing": [ "0.0.1" ]                                     ↵
              │              │       }                                                             ↵
              │              │    }                                                                ↵
              │              │ }                                                                   ↵
              │              │ 
 by-tag       │ key value    │ {                                                                   ↵
              │              │    "tag": "key value",                                              ↵
              │              │    "releases": {                                                    ↵
              │              │       "pair": {                                                     ↵
              │              │          "testing": [ "0.0.1" ]                                     ↵
              │              │       }                                                             ↵
              │              │    }                                                                ↵
              │              │ }                                                                   ↵
              │              │ </code></pre>

<p>Creates a new distribution, returning all of the JSON that needs to be written
to the mirror in order for the distribution to be indexed. The nickname of the
uploading user (owner) must be passed as the first argument. The SHA1 of the
distribution file must be passed as the second argument. All other metadata is
parsed from the JSON string, which should contain the complete contents of the
distribution's <code>META.json</code> file. The required keys in the JSON metadata are:</p>

<dl>
<dt>name</dt>
<dd>
<p>The name of the extension.</p>
</dd>

<dt>version</dt>
<dd>
<p>The extension version string. Will be normalized by <code>clean_semver()</code>.</p>
</dd>

<dt>license</dt>
<dd>
<p>The license or licenses.</p>
</dd>

<dt>maintainer</dt>
<dd>
<p>The distribution maintainer or maintainers.</p>
</dd>

<dt>abstract</dt>
<dd>
<p>Short description of the distribution.</p>
</dd>

</dl>

<p>See the <a href="http://github.com/theory/pgxn/wiki/PGXN-Meta-Spec">PGXN Meta Spec</a>
for the complete list of specified keys.</p>

<p>With this data, <code>add_distribution()</code> does the following things:</p>

<ul>
<li><p>Parses the JSON string and validates that all required keys are present.
Throws an exception if they're not.</p></li>
<li><p>Creates a new metadata structure and stores all the required and many of the
optional meta spec keys, as well as the SHA1 of the distribution file and
the owner's nickname.</p></li>
<li><p>Normalizes all of the version numbers found in the metadata into compliant
semantic version strings. See
<a href="http://search.cpan.org/dist/SemVer/lib/SemVer.pm#declare"><code>SemVer-&gt;normal</code></a>
for details on how non-compliant version strings are converted. Versions
that cannot be normalized will trigger an exception.</p></li>
<li><p>Specifies that the provided extension is the same as the distribution name
and version if no "provides" metadata is present in the distribution
metadata.</p></li>
<li><p>Validates that the uploading user is owner or co-owner of all provided
extensions. If no one is listed as owner of one or more included extensions,
the user will be assigned ownership. If the user is not owner or co-owner of
any included extensions, an exception will be thrown.</p></li>
<li><p>Inserts the distribution data into the <code>distributions</code> table.</p></li>
<li><p>Inserts records for all included exentions into the
<code>distribution_extensions</code> table.</p></li>
<li><p>Inserts records for all associated tags into the <code>distribution_tags</code> table.</p></li>
</ul>

<p>Once all this work is done, <code>add_distribution()</code> returns a relation with the
following columns:</p>

<dl>
<dt>template</dt>
<dd>
<p>Name of a mirror URI template.</p>
</dd>

<dt>subject</dt>
<dd>
<p>The subject of the metadata to be written, such as the name of a
distribution, extension, owner, or tag.</p>
</dd>

<dt>json</dt>
<dd>
<p>The JSON-formatted metadata for the subject, which the application should
write to the fie specified by the template.</p>
</dd>

</dl>

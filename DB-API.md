PGXN Manager Database API
=========================

This is the documentation of the PGXN database functions available to the "pgxn" user, which is the database user as which the app will connect to the database. It's generated using [`gendoc`](http://github.com/theory/pgxn-manager/blob/master/bin/gendoc), a simple SQL file parser that looks for function declarations and embedded [MultiMarkdown](http://fletcherpenney.net/multimarkdown/users_guide/multimarkdown_syntax_guide/). It is then run through `MultiMarkdown.pl` to generate HTML for this page. (Alas, the [GitHub markup library](http://github.com/github/markup) does not (yet) support MultiMarkdown).

<h1 id="pgxnmanagerdatabaseapi">PGXN Manager Database API</h1>

<h2 id="contents">Contents</h2>

<ul>
<li>public
<ul>
<li><a href="#rand_str_of_len"><code>rand_str_of_len</code></a></li>
<li><a href="#forgot_password"><code>forgot_password</code></a></li>
<li><a href="#json_key"><code>json_key</code></a></li>
<li><a href="#json_value"><code>json_value</code></a></li>
<li><a href="#grant_coownership"><code>grant_coownership</code></a></li>
<li><a href="#revoke_coownership"><code>revoke_coownership</code></a></li>
<li><a href="#transfer_ownership"><code>transfer_ownership</code></a></li>
<li><a href="#is_admin"><code>is_admin</code></a></li>
<li><a href="#insert_mirror"><code>insert_mirror</code></a></li>
<li><a href="#update_mirror"><code>update_mirror</code></a></li>
<li><a href="#delete_mirror"><code>delete_mirror</code></a></li>
<li><a href="#munge_email"><code>munge_email</code></a></li>
<li><a href="#get_mirrors_json"><code>get_mirrors_json</code></a></li>
<li><a href="#extension_json"><code>extension_json</code></a></li>
<li><a href="#utc_date"><code>utc_date</code></a></li>
<li><a href="#dist_json"><code>dist_json</code></a></li>
<li><a href="#tag_json"><code>tag_json</code></a></li>
<li><a href="#user_json"><code>user_json</code></a></li>
<li><a href="#tag_stats_json"><code>tag_stats_json</code></a></li>
<li><a href="#user_stats_json"><code>user_stats_json</code></a></li>
<li><a href="#extension_stats_json"><code>extension_stats_json</code></a></li>
<li><a href="#dist_stats_json"><code>dist_stats_json</code></a></li>
<li><a href="#summary_stats_json"><code>summary_stats_json</code></a></li>
<li><a href="#all_stats_json"><code>all_stats_json</code></a></li>
<li><a href="#get_distribution"><code>get_distribution</code></a></li>
<li><a href="#check_dist_version"><code>check_dist_version</code></a></li>
<li><a href="#add_distribution"><code>add_distribution</code></a></li>
<li><a href="#update_distribution"><code>update_distribution</code></a></li>
<li><a href="#insert_user"><code>insert_user</code></a></li>
<li><a href="#change_password"><code>change_password</code></a></li>
<li><a href="#clear_password"><code>clear_password</code></a></li>
<li><a href="#update_user"><code>update_user</code></a></li>
<li><a href="#log_visit"><code>log_visit</code></a></li>
<li><a href="#set_user_status"><code>set_user_status</code></a></li>
<li><a href="#set_user_admin"><code>set_user_admin</code></a></li>
<li><a href="#authenticate_user"><code>authenticate_user</code></a></li>
<li><a href="#reset_password"><code>reset_password</code></a></li>
</ul></li>
</ul>

<h2 id="public">public</h2>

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
TEXT
</dd>

</dl>

<pre><code>% SELECT rand_str_of_len(12);
 rand_str_of_len 
─────────────────
 i5cvbMF849hp
</code></pre>

<p>Returns a random string of ASCII alphanumeric characters of the specified
length. Borrowed <a href="https://www.depesz.com/2007/06/25/random-text-record-identifiers/">from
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
TEXT
</dd>

</dl>

<pre><code>% SELECT forgot_password('theory');
       forgot_password        
──────────────────────────────
 {G8Gxz,justatheory@pgxn.org}
</code></pre>

<p>Creates a password reset token for the specified nickname. The user must be
active. The return value is a two-element array. The first value is the token,
and the second the email address of the user. The token will be set to expire
1 day from creation. Returns <code>NULL</code> if the token cannot be created (because no
user exists for the specified nickname or the user is not ative).</p>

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
TEXT
</dd>

</dl>

<pre><code>% SELECT json_key('foo');
 json_key 
──────────
 "foo"
</code></pre>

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
TEXT
</dd>

</dl>

<pre><code>% SELECT json_value('foo'), json_value(NULL), json_value(NULL, 'default'),
         json_value(NULL, NULL);
 json_value │ json_value │ json_value │ json_value 
────────────┼────────────┼────────────┼────────────
 "foo"      │ null       │ default    │ 
</code></pre>

<p>Encodes a text value as a JSON string. If the string is <code>NULL</code>, the second
argument will be used as a fallback. If there is no second argument, it will
fall back to "null".</p>

<h3 id="grant_coownership"><code>grant_coownership</code></h3>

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
BOOLEAN
</dd>

</dl>

<pre><code>% SELECT grant_coownership('theory', 'strongrrl', ARRAY['pair', 'pgtap']);
 grant_coownership 
───────────────────
 t
</code></pre>

<p>Grants co-ownership to one or more extensions. The first argument is the
nickname of the uesr inserting the co-owner. Said user must either be and
admin or own <em>all</em> of the specified extensions. The second argument is the
nickname of the user being granted co-ownership. This name must not be the
same name as the owner. The third argument is an array of the names of the
extensions to which co-ownership is to be granted.</p>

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
BOOLEAN
</dd>

</dl>

<pre><code>% SELECT revoke_coownership('theory', 'strongrrl', ARRAY['pair', 'pgtap']);
 revoke_coownership 
────────────────────
 t
</code></pre>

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
BOOLEAN
</dd>

</dl>

<pre><code>% SELECT transfer_ownership('theory', 'strongrrl', ARRAY['pair', 'pgtap']);
 transfer_ownership 
────────────────────
 t
</code></pre>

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
BOOLEAN
</dd>

</dl>

<pre><code>SELECT is_admin('username');
</code></pre>

<p>Returns true if the named user is an admin, and false if not.</p>

<h3 id="insert_mirror"><code>insert_mirror</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN admin LABEL</li>
<li>IN uri URI</li>
<li>IN frequency TEXT</li>
<li>IN location TEXT</li>
<li>IN organization TEXT</li>
<li>IN timezone TIMEZONE</li>
<li>IN email EMAIL</li>
<li>IN bandwidth TEXT</li>
<li>IN src URI</li>
<li>IN rsync URI DEFAULT NULL</li>
<li>IN notes TEXT DEFAULT NULL</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
BOOLEAN
</dd>

</dl>

<pre><code>% SELECT insert_mirror(
    admin        := 'theory',
    uri          := 'https://kineticode.com/pgxn/',
    frequency    := 'hourly',
    location     := 'Portland, OR, USA',
    bandwidth    := '10MBps',
    organization := 'Kineticode, Inc.',
    timezone     := 'America/Los_Angeles',
    email        := 'pgxn@kineticode.com',
    src          := 'rsync://master.pgxn.org/pgxn/',
    rsync        := 'rsync://pgxn.kineticode.com/pgxn/',
    notes        := 'This is a note'
);
 insert_mirror 
───────────────
 t
(1 row)
</code></pre>

<p>Inserts a mirror. The user specified as the first parameter must be an
administrator or else an exception will be thrown. All arguments are required
except <code>rsync</code> and <code>notes</code>. Returns true on succesful insert and false on
failure (probably impossible, normally an exception will be thrown on
failure).</p>

<h3 id="update_mirror"><code>update_mirror</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN admin LABEL</li>
<li>IN old_uri URI</li>
<li>IN uri URI DEFAULT NULL</li>
<li>IN frequency TEXT DEFAULT NULL</li>
<li>IN location TEXT DEFAULT NULL</li>
<li>IN organization TEXT DEFAULT NULL</li>
<li>IN timezone TIMEZONE DEFAULT NULL</li>
<li>IN email EMAIL DEFAULT NULL</li>
<li>IN bandwidth TEXT DEFAULT NULL</li>
<li>IN src URI DEFAULT NULL</li>
<li>IN rsync URI DEFAULT NULL</li>
<li>IN notes TEXT DEFAULT NULL</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
BOOLEAN
</dd>

</dl>

<pre><code>% SELECT udpate_mirror(
    admin        := 'theory',
    old_uri      := 'https://kineticode.com/pgxn/',
    uri          := 'https://pgxn.kineticode.com/',
    frequency    := 'hourly',
    location     := 'Portland, OR, USA',
    bandwidth    := '10MBps',
    organization := 'Kineticode, Inc.',
    timezone     := 'America/Los_Angeles',
    email        := 'pgxn@kineticode.com',
    src          := 'rsync://master.pgxn.org/pgxn/',
    rsync        := 'rsync://pgxn.kineticode.com/pgxn/',
    notes        := 'This is a note'
);
 update_mirror 
───────────────
 t
(1 row)
</code></pre>

<p>Updates a mirror. The user specified as the first parameter must be an
administrator or else an exception will be thrown. The <code>old_uri</code> parameter
must contain the existing URI of the mirror and is required. All other
paramters are optional. Returns true on succesful update and false on failure,
which will happen if the existing URI cannot be found in the database.</p>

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
BOOLEAN
</dd>

</dl>

<pre><code>% SELECT delete_mirror('theory', 'https://kineticode.com/pgxn/');
 delete_mirror 
───────────────
 t
</code></pre>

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
TEXT
</dd>

</dl>

<pre><code>% SELECT munge_email('foo@bar.com');
 munge_email 
─────────────
 bar.com|foo
</code></pre>

<p>Munges an email address. This is for use in <code>mirrors.json</code>, just to have a bit
of obfuscation. All it does is move the username to the end, separated from
the domain name by a pipe. So "foo@bar.com" becomes "bar.com|foo".</p>

<h3 id="get_mirrors_json"><code>get_mirrors_json</code></h3>

<dl>
<dt>Returns</dt>
<dd>
TEXT
</dd>

</dl>

<pre><code>% SELECT get_mirrors_json();
                get_mirrors_json                 
─────────────────────────────────────────────────
 [                                              ↵
    {                                           ↵
       "uri": "https://example.com/pgxn/",      ↵
       "frequency": "hourly",                   ↵
       "location": "Portland, OR, USA",         ↵
       "organization": "Kineticode, Inc.",      ↵
       "timezone": "America/Los_Angeles",       ↵
       "email": "example.com|pgxn",             ↵
       "bandwidth": "10MBps",                   ↵
       "src": "rsync://master.pgxn.org/pgxn/"   ↵
    },                                          ↵
    {                                           ↵
       "uri": "https://pgxn.example.net/",      ↵
       "frequency": "daily",                    ↵
       "location": "Portland, OR, USA",         ↵
       "organization": "David E. Wheeler",      ↵
       "timezone": "America/Los_Angeles",       ↵
       "email": "example.net|pgxn",             ↵
       "bandwidth": "Cable",                    ↵
       "src": "rsync://master.pgxn.org/pgxn/",  ↵
       "rsync": "rsync://master.pgxn.org/pgxn/",↵
       "notes": "These be some notes, yo"       ↵
    }                                           ↵
 ]                                              ↵
</code></pre>

<p>Returns the JSON for the <code>mirrors.json</code> file. The format is an array of JSON
objects. All the required fields will be present, and the optional fields
"rsync" and "notes" will be present only if they have values.</p>

<h3 id="extension_json"><code>extension_json</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN dist TERM</li>
<li>IN version SEMVER</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
TABLE (
  extension TERM,
  json TEXT
)
</dd>

</dl>

<pre><code>% SELECT * FROM extension_json('pair', '1.2.0');
 extension │                                 json                                 
───────────┼──────────────────────────────────────────────────────────────────────
 pair      │ {                                                                   ↵
           │    "extension": "pair",                                             ↵
           │    "latest": "testing",                                             ↵
           │    "stable": { "dist": "pair", "version": "1.0.0" },                ↵
           │    "testing": { "dist": "pair", "version": "1.2.0" },               ↵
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
           │    "stable": { "dist": "pair", "version": "1.0.0" },                ↵
           │    "testing": { "dist": "pair", "version": "1.2.0" },               ↵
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
           │ 
</code></pre>

<p>Returns a set of extensions and their JSON metadata for a given distribution
version. In the above example, the "pair" and "trip" extensions are both in
the "pair 1.0.0" distribution. Each has data indicating its latest stable,
testing, and unstable versions (as appropriate) and the distribution details
for every released version in descending by extension version number.</p>

<h3 id="utc_date"><code>utc_date</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN $1 TIMESTAMPTZ</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
TEXT
</dd>

</dl>

<pre><code>% select utc_date(now());
       utc_date
──────────────────────
 2011-04-07T22:42:08Z
</code></pre>

<p>Returns a string representation of a <code>timestamp with timezone</code> value in UTC
and formatted in strict ISO-8601 format, always with the ending "Z" for "Zulu
time" (UTC).</p>

<h3 id="dist_json"><code>dist_json</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN dist TERM</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
TEXT
</dd>

</dl>

<pre><code>% SELECT * FROM dist_json('pair');
                           dist_json
────────────────────────────────────────────────────────────────
 {                                                             ↵
    "name": "pair",                                            ↵
    "releases": {                                              ↵
       "stable": [                                             ↵
          {"version": "0.1.1", "date": "2010-10-29T22:44:42Z"},↵
          {"version": "0.1.0", "date": "2010-10-19T03:59:54Z"} ↵
       ]                                                       ↵
    }                                                          ↵
 }                                                             ↵
</code></pre>

<p>Returns a JSON string describing a distribution, including all of its released
versions and their dates.</p>

<h3 id="tag_json"><code>tag_json</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN dist TERM</li>
<li>IN version SEMVER</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
TABLE (
  tag TAG,
  json TEXT
)
</dd>

</dl>

<pre><code>% SELECT * FROM tag_json('pair', '0.1.0');
        tag        │                               json                                
───────────────────┼───────────────────────────────────────────────────────────────────
 key value         │ {                                                                ↵
                   │    "tag": "key value",                                           ↵
                   │    "releases": {                                                 ↵
                   │       "pair": {                                                  ↵
                   │          "stable": [                                             ↵
                   │             {"version": "0.1.1", "date": "2010-10-29T22:44:42Z"} ↵
                   │          ]                                                       ↵
                   │       },                                                         ↵
                   │       "trip": {                                                  ↵
                   │          "stable": [                                             ↵
                   │             {"version": "0.0.1", "date": "2010-09-25T15:48:39Z"} ↵
                   │          ]                                                       ↵
                   │       }                                                          ↵
                   │    }                                                             ↵
                   │ }                                                                ↵
                   │ 
 ordered pair      │ {                                                                ↵
                   │    "tag": "ordered pair",                                        ↵
                   │    "releases": {                                                 ↵
                   │       "pair": {                                                  ↵
                   │          "stable": [                                             ↵
                   │             {"version": "0.1.1", "date": "2010-10-29T22:44:42Z"},↵
                   │             {"version": "0.1.0", "date": "2010-10-19T03:59:54Z"} ↵
                   │          ],                                                      ↵
                   │          "testing": [                                            ↵
                   │             {"version": "0.0.5", "date": "2010-10-10T14:35:18Z"} ↵
                   │          ]                                                       ↵
                   │       }                                                          ↵
                   │    }                                                             ↵
                   │ }                                                                ↵
                   │ 
</code></pre>

<p>For a given distribution and version, returns a set of tags and the JSON to
describe them. In this example, pair 0.1.0 has two tags. The tag "key value "
is associated with pgtap 0.1.1 and trip 0.0.1. The tag "ordered pair", on the
other hand, is associcated with three versions of the "pair" distribution, as
well.</p>

<h3 id="user_json"><code>user_json</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN nickname LABEL</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
TEXT
</dd>

</dl>

<pre><code>% SELECT user_json('theory');
                            user_json
───────────────────────────────────────────────────────────────────
 {                                                                ↵
    "nickname": "theory",                                         ↵
    "name": "David E. Wheeler",                                   ↵
    "email": "david@justatheory.com",                             ↵
    "uri": "https://justatheory.com/",                             ↵
    "twitter": "theory",                                          ↵
    "releases": {                                                 ↵
       "pair": {                                                  ↵
          "stable": [                                             ↵
             {"version": "0.1.1", "date": "2010-10-29T22:44:42Z"},↵
             {"version": "0.1.0", "date": "2010-10-19T03:59:54Z"} ↵
          ]                                                       ↵
       },                                                         ↵
       "pgTAP": {                                                 ↵
          "stable": [                                             ↵
             {"version": "0.25.0", "date": "2011-02-02T03:25:17Z"}↵
          ]                                                       ↵
       }                                                          ↵
    }                                                             ↵
 }                                                                ↵
</code></pre>

<p>Returns a JSON string describing the given user, including all versions and
release dates of the distributions the user owns. The included distribution
versions are only the versions owned by the user; if someone else uploaded a
different version of the distribution, that version will not be owned by this
user and thus not included in the JSON.</p>

<h3 id="tag_stats_json"><code>tag_stats_json</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN num_popular INT DEFAULT 56</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
TEXT
</dd>

</dl>

<pre><code>% select tag_stats_json(4);
                tag_stats_json
──────────────────────────────────────────────
 {                                           ↵
    "count": 212,                            ↵
    "popular": [                             ↵
       {"tag": "data types", "dists": 4},    ↵
       {"tag": "key value", "dists": 2},     ↵
       {"tag": "france", "dists": 1},        ↵
       {"tag": "key value pair", "dists": 1} ↵
    ]                                        ↵
 }                                           ↵
</code></pre>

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
<dd>
<ul>
<li>IN num_prolific INT DEFAULT 56</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
TEXT
</dd>

</dl>

<pre><code>% select user_stats_json();
                                   user_stats_json
──────────────────────────────────────────────────────────────────────────────────────
 {                                                                                   ↵
    "count": 256,                                                                    ↵
    "prolific": [                                                                    ↵
       {"nickname": "theory", "name": "David E. Wheeler", "dists": 3, "releases": 4},↵
       {"nickname": "daamien", "name": "damien clochard", "dists": 1, "releases": 2},↵
       {"nickname": "umitanuki", "name": "Hitoshi Harada", "dists": 1, "releases": 1}↵
    ]                                                                                ↵
 }                                                                                   ↵
</code></pre>

<p>Returns a JSON string with user statistics. These include:</p>

<ul>
<li><code>count</code>: A count of the number of users in the database.</li>
<li><code>prolific</code>: A list of the most prolific users, measured by the number of
distributions they've released. A count of the number of <em>releases</em> is
also included, though it does not determine prolificness.</li>
</ul>

<p>Pass in the optional <code>num_prolific</code> parameter to limit the number of user that
appear in the prolific list. The default limit is 56.</p>

<h3 id="extension_stats_json"><code>extension_stats_json</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN num_recent INT DEFAULT 56</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
TEXT
</dd>

</dl>

<pre><code>% select extension_stats_json();
                             extension_stats_json
───────────────────────────────────────────────────────────────────────────────
 {                                                                            ↵
    "count": 125,                                                             ↵
    "recent": [                                                               ↵
       {                                                                      ↵
          "extension": "countnulls",                                          ↵
          "abstract": "Simple function to count the number of NULL arguments",↵
          "ext_version": "1.0.0",                                             ↵
          "dist": "countnulls",                                               ↵
          "version": "1.0.0",                                                 ↵
          "date": "2011-03-15T16:44:26Z",                                     ↵
          "user": "alexk",                                                    ↵
          "user_name": "Alexey Klyukin"                                       ↵
       },                                                                     ↵
       {                                                                      ↵
          "extension": "pgtap",                                               ↵
          "abstract": "Unit testing for PostgreSQL",                          ↵
          "ext_version": "0.25.0",                                            ↵
          "dist": "pgTAP",                                                    ↵
          "version": "0.25.0",                                                ↵
          "date": "2011-02-02T03:25:17Z",                                     ↵
          "user": "theory",                                                   ↵
          "user_name": "David E. Wheeler"                                     ↵
       },                                                                     ↵
       {                                                                      ↵
          "extension": "pg_french_datatypes",                                 ↵
          "abstract": "french-centric data type",                             ↵
          "ext_version": "0.1.1",                                             ↵
          "dist": "pg_french_datatypes",                                      ↵
          "version": "0.1.1",                                                 ↵
          "date": "2011-01-30T16:51:16Z",                                     ↵
          "user": "daamien",                                                  ↵
          "user_name": "damien clochard"                                      ↵
       }                                                                      ↵
</code></pre>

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
<dd>
<ul>
<li>IN num_recent INT DEFAULT 56</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
TEXT
</dd>

</dl>

<pre><code>% select dist_stats_json(3);
                                dist_stats_json
───────────────────────────────────────────────────────────────────────────────
 {                                                                            ↵
    "count": 92,                                                              ↵
    "releases": 345,                                                          ↵
    "recent": [                                                               ↵
       {                                                                      ↵
          "dist": "countnulls",                                               ↵
          "version": "1.0.0",                                                 ↵
          "abstract": "Simple function to count the number of NULL arguments",↵
          "date": "2011-03-15T16:44:26Z",                                     ↵
          "user": "alexk",                                                    ↵
          "user_name": "Alexey Klyukin"                                       ↵
       },                                                                     ↵
       {                                                                      ↵
          "dist": "pgTAP",                                                    ↵
          "version": "0.25.0",                                                ↵
          "abstract": "Unit testing for PostgreSQL",                          ↵
          "date": "2011-02-02T03:25:17Z",                                     ↵
          "user": "theory",                                                   ↵
          "user_name": "David E. Wheeler"                                     ↵
       },                                                                     ↵
       {                                                                      ↵
          "dist": "pg_french_datatypes",                                      ↵
          "version": "0.1.1",                                                 ↵
          "abstract": "french-centric data type",                             ↵
          "date": "2011-01-30T16:51:16Z",                                     ↵
          "user": "daamien",                                                  ↵
          "user_name": "damien clochard"                                      ↵
       }                                                                      ↵
    ]                                                                         ↵
 }                                                                            ↵
</code></pre>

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
<dd>
TEXT
</dd>

</dl>

<pre><code>% select summary_stats_json();
  summary_stats_json
────────────────────────
 {                     ↵
     "dists": 92,      ↵
     "releases": 345,  ↵
     "extensions": 125,↵
     "users": 256,     ↵
     "tags": 112,      ↵
     "mirrors": 8      ↵
 }                     ↵
</code></pre>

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
<dd>
<ul>
<li>IN num_to_list INT DEFAULT 56</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
TABLE (
  stats_name TEXT,
  json TEXT
)
</dd>

</dl>

<pre><code>% select all_stats_json();
 stats_name   │                                 json
──────────────┼─────────────────────────────────────────────────────────────
 dist         | {                                                          ↵
              │    "count": 92,                                            ↵
              │    "releases": 345,                                        ↵
              │    "recent": [                                             ↵
              │       {                                                    ↵
              │          "dist": "pair",                                   ↵
              │          "version": "0.0.1",                               ↵
              │          "abstract": "Ordered pair",                       ↵
              │          "date": "2011-03-15T16:44:26Z",                   ↵
              │          "user": "theory",                                 ↵
              │          "user_name": "David Wheeler"                      ↵
              │       },                                                   ↵
              │       {                                                    ↵
              │           "dist": "pg_french_datatypes",                   ↵
              │           "version": "0.1.1",                              ↵
              │           "abstract": "french-centric data type",          ↵
              │           "date": "2011-01-30T16:51:16Z",                  ↵
              │           "user": "daamien",                               ↵
              │           "user_name": "damien clochard"                   ↵
              │       }                                                    ↵
              │    ]                                                       ↵
              │ }                                                          ↵
 extension    │                                                            ↵
              │ {                                                          ↵
              │    "count": 125,                                           ↵
              │    "recent": [                                             ↵
              │       {                                                    ↵
              │          "extension": "pair",                              ↵
              │          "abstract": "Ordered pair",                       ↵
              │          "ext_version": "0.0.1",                           ↵
              │          "dist": "pair",                                   ↵
              │          "version": "0.0.1",                               ↵
              │          "date": "2011-03-15T16:44:26Z",                   ↵
              │          "user": "theory",                                 ↵
              │          "user_name": "David Wheeler"                      ↵
              │       },                                                   ↵
              │       {                                                    ↵
              │          "extension": "pg_french_datatypes",               ↵
              │          "abstract": "french-centric data type",           ↵
              │          "ext_version": "0.1.1",                           ↵
              │          "dist": "pg_french_datatypes",                    ↵
              │          "version": "0.1.1",                               ↵
              │          "date": "2011-01-30T16:51:16Z",                   ↵
              │          "user": "daamien",                                ↵
              │          "user_name": "damien clochard"                    ↵
              │       }                                                    ↵
              │    ]                                                       ↵
              │ }                                                          ↵
              │                                                            ↵
 user         │ {                                                          ↵
              │    "count": 256,                                           ↵
              │    "prolific": [                                           ↵
              │       {"nickname": "theory", "dists": 3, "releases": 4},   ↵
              │       {"nickname": "daamien", "dists": 1, "releases": 2},  ↵
              │       {"nickname": "umitanuki", "dists": 1, "releases": 1} ↵
              │    ]                                                       ↵
              │ }                                                          ↵
              │                                                            ↵
 tag          │ {                                                          ↵
              │    "count": 212,                                           ↵
              │    "popular": [                                            ↵
              │       {"tag": "data types", "dists": 4},                   ↵
              │       {"tag": "key value", "dists": 2},                    ↵
              │       {"tag": "france", "dists": 1},                       ↵
              │       {"tag": "key value pair", "dists": 1}                ↵
              │     ]                                                      ↵
              │ }                                                          ↵
              │                                                            ↵
 summary      │ {                                                          ↵
              │    "dists": 92,                                            ↵
              │    "releases": 345,                                        ↵
              │    "extensions": 125,                                      ↵
              │    "users": 256,                                           ↵
              │    "tags": 112,                                            ↵
              │    "mirrors": 8                                            ↵
              │ }                                                          ↵
              │                                                            ↵
</code></pre>

<p>Returns a table of all the system stats. The first column, <code>stats_name</code>,
contains the name of the statistics file. The second column contains the
statistics in JSON format.</p>

<h3 id="get_distribution"><code>get_distribution</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN dist TERM</li>
<li>IN version SEMVER</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
TABLE (
  template TEXT,
  subject TEXT,
  json TEXT
)
</dd>

</dl>

<p>Returns all of the metadata updates to be stored for a given distribution. The
output is the same as for <code>add_distribution()</code>, but the distribution must
already exist in the database. Useful for reindexing a distribution or
re-generating metadata files. If the distribution or its version do not exist,
no rows will be returned.</p>

<h3 id="check_dist_version"><code>check_dist_version</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN dist TERM</li>
<li>IN version SEMVER</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
VOID
</dd>

</dl>

<pre><code>SELECT check_dist_version('pair', '1.2.0');
check_dist_version
--------------------
</code></pre>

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

<p>The first case applies if it's a new distribution name.</p>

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
<dd>
<ul>
<li>IN nick LABEL</li>
<li>IN sha1 TEXT</li>
<li>IN meta TEXT</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
TABLE (
  template TEXT,
  subject TEXT,
  json TEXT
)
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
        "pair": {
            "file": "pair.sql.in",
            "version": "0.02.02",
            "abstract": "A key/value data type"
        },
        "trip": {
            "file": "trip.sql.in",
            "version": "0.02.01",
            "abstract": "A triple data type"
        }
    },
    "release_status": "testing"
}');

 template  │   subject    │                                 json                                 
───────────┼──────────────┼──────────────────────────────────────────────────────────────────────
 meta      │ pair         │ {                                                                   ↵
           │              │    "name": "pair",                                                  ↵
           │              │    "abstract": "Ordered pair",                                      ↵
           │              │    "version": "0.0.1",                                              ↵
           │              │    "maintainer": "theory",                                          ↵
           │              │    "date": "2011-03-15T16:44:26Z",                                  ↵
           │              │    "release_status": "testing",                                     ↵
           │              │    "user": "theory",                                                ↵
           │              │    "sha1": "ebf381e2e1e5767fb068d1c4423a9d9f122c2dc6",              ↵
           │              │    "license": "postgresql",                                         ↵
           │              │    "provides": {                                                    ↵
           │              │       "pair": {                                                     ↵
           │              │          "file": "pair.sql.in",                                     ↵
           │              │          "version": "0.2.2",                                        ↵
           │              │          "abstract": "A key/value data type"                        ↵
           │              │       },                                                            ↵
           │              │       "trip": {                                                     ↵
           │              │          "file": "trip.sql.in",                                     ↵
           │              │          "version": "0.2.1"                                         ↵
           │              │          "abstract": "A triple data type"                           ↵
           │              │       }                                                             ↵
           │              │    },                                                               ↵
           │              │    "tags": ["ordered pair", "key value"]                            ↵
           │              │ }                                                                   ↵
           │              │ 
 dist      │ pair         │ {                                                                   ↵
           │              │    "name": "pair",                                                  ↵
           │              │    "releases": {                                                    ↵
           │              │       "testing": ["0.0.1"]                                          ↵
           │              │    }                                                                ↵
           │              │ }                                                                   ↵
           │              │ 
 extension │ pair         │ {                                                                   ↵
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
 extension │ trip         │ {                                                                   ↵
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
 user      │ theory       │ {                                                                   ↵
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
 tag       │ ordered pair │ {                                                                   ↵
           │              │    "tag": "ordered pair",                                           ↵
           │              │    "releases": {                                                    ↵
           │              │       "pair": {                                                     ↵
           │              │          "testing": [ "0.0.1" ]                                     ↵
           │              │       }                                                             ↵
           │              │    }                                                                ↵
           │              │ }                                                                   ↵
           │              │ 
 tag       │ key value    │ {                                                                   ↵
           │              │    "tag": "key value",                                              ↵
           │              │    "releases": {                                                    ↵
           │              │       "pair": {                                                     ↵
           │              │          "testing": [ "0.0.1" ]                                     ↵
           │              │       }                                                             ↵
           │              │    }                                                                ↵
           │              │ }                                                                   ↵
           │              │                                                                     ↵
 stats     | dist         | {                                                                   ↵
           │              │    "count": 92,                                                     ↵
           │              │    "releases": 345,                                                 ↵
           │              │    "recent": [                                                      ↵
           │              │       {                                                             ↵
           │              │          "dist": "pair",                                            ↵
           │              │          "version": "0.0.1",                                        ↵
           │              │          "abstract": "Ordered pair",                                ↵
           │              │          "date": "2011-03-15T16:44:26Z",                            ↵
           │              │          "user": "theory",                                          ↵
           │              │          "user_name": "David Wheeler"                               ↵
           │              │       },                                                            ↵
           │              │       {                                                             ↵
           │              │           "dist": "pg_french_datatypes",                            ↵
           │              │           "version": "0.1.1",                                       ↵
           │              │           "abstract": "french-centric data type",                   ↵
           │              │           "date": "2011-01-30T16:51:16Z",                           ↵
           │              │           "user": "daamien",                                        ↵
           │              │           "user_name": "damien clochard"                            ↵
           │              │       }                                                             ↵
           │              │    ]                                                                ↵
           │              │ }                                                                   ↵
 stats     │ extension    │                                                                     ↵
           │              │ {                                                                   ↵
           │              │    "count": 125,                                                    ↵
           │              │    "recent": [                                                      ↵
           │              │       {                                                             ↵
           │              │          "extension": "pair",                                       ↵
           │              │          "abstract": "Ordered pair",                                ↵
           │              │          "ext_version": "0.0.1",                                    ↵
           │              │          "dist": "pair",                                            ↵
           │              │          "version": "0.0.1",                                        ↵
           │              │          "date": "2011-03-15T16:44:26Z",                            ↵
           │              │          "user": "theory",                                          ↵
           │              │          "user_name": "David Wheeler"                               ↵
           │              │       },                                                            ↵
           │              │       {                                                             ↵
           │              │          "extension": "pg_french_datatypes",                        ↵
           │              │          "abstract": "french-centric data type",                    ↵
           │              │          "ext_version": "0.1.1",                                    ↵
           │              │          "dist": "pg_french_datatypes",                             ↵
           │              │          "version": "0.1.1",                                        ↵
           │              │          "date": "2011-01-30T16:51:16Z",                            ↵
           │              │          "user": "daamien",                                         ↵
           │              │          "user_name": "damien clochard"                             ↵
           │              │       }                                                             ↵
           │              │    ]                                                                ↵
           │              │ }                                                                   ↵
           │              │                                                                     ↵
 stats     │ user         │ {                                                                   ↵
           │              │    "count": 256,                                                    ↵
           │              │    "prolific": [                                                    ↵
           │              │       {"nickname": "theory", "dists": 3, "releases": 4},            ↵
           │              │       {"nickname": "daamien", "dists": 1, "releases": 2},           ↵
           │              │       {"nickname": "umitanuki", "dists": 1, "releases": 1}          ↵
           │              │    ]                                                                ↵
           │              │ }                                                                   ↵
           │              │                                                                     ↵
 stats     │ tag          │ {                                                                   ↵
           │              │    "count": 212,                                                    ↵
           │              │    "popular": [                                                     ↵
           │              │       {"tag": "data types", "dists": 4},                            ↵
           │              │       {"tag": "key value", "dists": 2},                             ↵
           │              │       {"tag": "france", "dists": 1},                                ↵
           │              │       {"tag": "key value pair", "dists": 1}                         ↵
           │              │     ]                                                               ↵
           │              │ }                                                                   ↵
           │              │                                                                     ↵
 stats     │ summary      │ {                                                                   ↵
           │              │    "dists": 92,                                                     ↵
           │              │    "releases": 345,                                                 ↵
           │              │    "extensions": 125,                                               ↵
           │              │    "users": 256,                                                    ↵
           │              │    "tags": 112,                                                     ↵
           │              │    "mirrors": 8                                                     ↵
           │              │ }                                                                   ↵
           │              │                                                                     ↵
</code></pre>

<p>Creates a new distribution, returning all of the JSON that needs to be written
to the mirror in order for the distribution to be indexed. The nickname of the
uploading user must be passed as the first argument. The SHA1 of the
distribution file must be passed as the second argument. All other metadata is
parsed from the JSON string, which should contain the complete contents of the
distribution's <code>META.json</code> file. The required keys in the JSON metadata are:</p>

<dl>
<dt>name</dt>
<dd>
The name of the extension.
</dd>

<dt>version</dt>
<dd>
The extension version string. Will be normalized by <code>clean_semver()</code>.
</dd>

<dt>license</dt>
<dd>
The license or licenses.
</dd>

<dt>maintainer</dt>
<dd>
The distribution maintainer or maintainers.
</dd>

<dt>abstract</dt>
<dd>
Short description of the distribution.
</dd>

</dl>

<p>See the <a href="https://pgxn.org/spec/">PGXN Meta Spec</a>
for the complete list of specified keys.</p>

<p>With this data, <code>add_distribution()</code> does the following things:</p>

<ul>
<li><p>Parses the JSON string and validates that all required keys are present.
Throws an exception if they're not.</p></li>
<li><p>Creates a new metadata structure and stores all the required and many of the
optional meta spec keys, as well as the SHA1 of the distribution file, the
release date, and the user's nickname.</p></li>
<li><p>Normalizes all of the version numbers found in the metadata into compliant
semantic version strings. See
<a href="https://metacpan.org/pod/distribution/SemVer/lib/SemVer.pm#normal"><code>SemVer-&gt;normal</code></a>
for details on how non-compliant version strings are converted. Versions
that cannot be normalized will trigger an exception.</p></li>
<li><p>Specifies that the provided extension is the same as the distribution name
and version if no "provides" metadata is present in the distribution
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
<dd>
Name of a mirror URI template.
</dd>

<dt>subject</dt>
<dd>
The subject of the metadata to be written, such as the name of a
distribution, extension, user, tag, or statistics.
</dd>

<dt>json</dt>
<dd>
The JSON-formatted metadata for the subject, which the application should
write to the fie specified by the template.
</dd>

</dl>

<h3 id="update_distribution"><code>update_distribution</code></h3>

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
TABLE (
  template TEXT,
  subject TEXT,
  json TEXT
)
</dd>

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
you'll probably need to grant the user temporary co-ownership of all
extensions, re-index, and then revoke.</p>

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
<li>IN twitter CITEXT DEFAULT NULL</li>
<li>IN why TEXT DEFAULT NULL</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
BOOLEAN
</dd>

</dl>

<pre><code>% SELECT insert_user(
    nickname  := 'theory',
    password  := '***',
    full_name := 'David Wheeler',
    email     := 'theory@pgxn.org',
    uri       := 'https://justatheory.com/',
    twitter   := 'theory',
    why       := 'Because I’m a bitchin’ Pg developer, yo.'
);
 insert_user 
─────────────
 t
</code></pre>

<p>Inserts a new user into the database. The nickname must not already exist or
an exception will be thrown. The password must be at least four characters
long or an exception will be thrown. The status will be set to "new" and the
<code>set_by</code> set to the new user's nickname. The other parameters are:</p>

<dl>
<dt>full_name</dt>
<dd>
The full name of the user.
</dd>

<dt>email</dt>
<dd>
The email address of the user. Must be a valid email address as verified by
<a href="https://metacpan.org/pod/Email::Valid">Email::Valid</a>.
</dd>

<dt>uri</dt>
<dd>
Optional URI for the user. Should be a valid URI as verified by
<a href="https://metacpan.org/pod/Data::Validate::URI">Data::Validate::URI</a>.
</dd>

<dt>twitter</dt>
<dd>
Optional Twitter username. Case-insensitive. A leading "@" will be removed.
</dd>

<dt>why</dt>
<dd>
Optional text from the user explaining why she should be allowed access.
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
BOOLEAN
</dd>

</dl>

<pre><code>% SELECT change_password('strongrrl', '****', 'whatever');
 change_password 
─────────────────
 t
</code></pre>

<p>Changes a user's password. The user must be active, and the old password must
match the existing password for the nickname or the password will not be set.
The password must be at least four charcters long or an exception will be
thrown. Returns true if the password was changed and false if it was not.</p>

<h3 id="clear_password"><code>clear_password</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN setter LABEL</li>
<li>IN nickname LABEL</li>
<li>IN reset_span INTERVAL</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
TEXT
</dd>

</dl>

<pre><code>% SELECT clear_password('theory', 'strongrrl', '1 week');
 clear_password 
────────────────────────────
 {1bhAo,strongrrl@pgxn.org}
</code></pre>

<p>Clears the password for the specified nickname and returns a password reset
token that's good for the specified reset span. The <code>setter</code> must be an admin;
an exception will be thrown if it is not. The user must be active. The return
value is a two-element array. The first value is the token, and the second the
email address of the user. The token will be set to expire 1 day from creation.
Returns <code>NULL</code> if the token cannot be created (because no user exists for the
specified nickname or the user is not ative).</p>

<h3 id="update_user"><code>update_user</code></h3>

<dl>
<dt>Parameters</dt>
<dd>
<ul>
<li>IN nickname LABEL</li>
<li>IN full_name TEXT DEFAULT NULL</li>
<li>IN email EMAIL DEFAULT NULL</li>
<li>IN uri URI DEFAULT NULL</li>
<li>IN twitter CITEXT DEFAULT NULL</li>
</ul>
</dd>

<dt>Returns</dt>
<dd>
BOOLEAN
</dd>

</dl>

<pre><code>% SELECT update_user(
    nickname  := 'theory',
    full_name := 'David E. Wheeler',
    email     := 'justatheory@pgxn.org',
    uri       := 'https://www.justatheory.com/',
    twitter   :- 'theory'
);
 update_user 
─────────────
 t
</code></pre>

<p>Update the specified user. The user must be active. The nickname cannot be
changed. The password can only be changed via <code>change_password()</code> or
<code>reset_password()</code>. Pass other attributes as:</p>

<dl>
<dt>full_name</dt>
<dd>
The full name of the user.
</dd>

<dt>email</dt>
<dd>
The email address of the user. Must be a valid email address as verified by
<a href="https://metacpan.org/pod/Email::Valid">Email::Valid</a>.
</dd>

<dt>uri</dt>
<dd>
Optional URI for the user. Should be a valid URI as verified by
<a href="https://metacpan.org/pod/Data::Validate::URI">Data::Validate::URI</a>.
</dd>

<dt>twitter</dt>
<dd>
Optional Twitter username. A leading "@" wil be removed.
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
BOOLEAN
</dd>

</dl>

<pre><code>% SELECT log_visit('theory');
 log_visit 
───────────
 t
</code></pre>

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
BOOLEAN
</dd>

</dl>

<pre><code>% SELECT set_user_status('admin', 'strongrrl', 'active');
 set_user_status 
─────────────────
 t
</code></pre>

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
BOOLEAN
</dd>

</dl>

<pre><code>% select set_user_admin('admin', 'strongrrl', true);
 set_user_admin 
────────────────
 t
</code></pre>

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
BOOLEAN
</dd>

</dl>

<pre><code>% select authenticate_user('admin', '*****');
 authenticate_user
────────────────
 t
</code></pre>

<p>Returns true if the user with the specified nickname exists, is active, and
the password matches. Also updates the value of the <code>visited_at</code> column for
the user to the current timestamp. Returns false if the nickname and password
don't match or the user is not active.</p>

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
BOOLEAN
</dd>

</dl>

<pre><code>% SELECT reset_password('G8Gxz', 'whatever');
 reset_password 
────────────────
 t
</code></pre>

<p>Pass in a token and a new password to reset a user password. The token must
exist and must not have expired and the associated user must be active. The
password must be at least four characters long or an exception will be thrown.
Returns <code>true</code> on success and <code>false</code> on failure.</p>

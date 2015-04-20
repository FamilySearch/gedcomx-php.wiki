# Getting Started with the FamilySearch PHP SDK

The purpose of this document is to help you get started using the gedcomx-php library and interating with the FamilySearch API. We will demonstrait how to do authentication using oAuth 2.0 as well as perform a basic person read using the FamilySearch API.

### Prerequisites
* [Register as a FamilySearch Developer](https://familysearchcommunity.force.com/Developer/FSDev_DevRegistration) to obtain sandbox access.
* Register an app to obtain an app key. See step 2 of the <a href="https://familysearch.org/developers/docs/guides/getting-started">Getting Started Guide Overview</a>.</li>
* (Optional) Create a person record on the FamilySearch Sandbox for testing.
* Be familiar with the PHP language and tools.
* Have PHP installed and configured on your local development environment.
  * Install PHP (version 5.4 or greater).
    * Windows: Use <a href="http://www.wampserver.com/en/">WampServer</a>, <a href="https://www.apachefriends.org/index.html">XAMPP</a>, or <a href="http://php.net/downloads.php">Manual Install</a>.
    * Mac OS X: PHP should be pre-installed, or use Mamp Server.
    * Linux: Use your package manager or build from source.
  * Install Composer. On <a href="https://getcomposer.org/doc/00-intro.md#installation-linux-unix-osx">Linux/Unix/OSX</a> install globally. On <a href="https://getcomposer.org/doc/00-intro.md#installation-windows">Windows</a> follow the instructions.
* Install <a href="http://git-scm.com/downloads">Git</a> for your platform (Mac OS, Windows, or Linux).  
Git is needed during the library installation.
**Note:** Mac developers might need to install the Xcode developer tools as part of this process. 
You can verify that PHP, Composer, and Git are installed using the following commands:
```sh
php -v
composer --version
git --version
```



<h3 id="scope">Scope</h3>

<p>This overview applies to web apps that use PHP to connect to the FamilySearch API. This document walks you through getting set up with your programming environment, installing the gedcomx-php SDK, authenticating, and reading a person record.</p>



<h2 id="the-familysearch-php-sdk">The FamilySearch PHP SDK</h2>

<p>FamilySearch has developed a Software Development Kit (SDK) to help you connect your PHP app with the FamilySearch API. The FamilySearch API utilizes the GEDCOM X RS specification. This specification has been implemented in the gedcomx-php library, which also includes the FamilySearch PHP SDK.</p>

<p>You can view more information about the gedcomx-php library here:</p>

<ul>
<li><a href="https://github.com/familysearch/gedcomx-php">Github Project</a></li>
<li><a href="https://familysearch.github.io/gedcomx-php/">Documentation</a></li>
</ul>



<h2 id="project-setup">Project Setup</h2>

<p><strong>Important!</strong> This document assumes you have a project directory in which you can place the sample code found below. This could be an existing PHP project, or you can create a new project by simply creating an empty directory in a location of your choice.</p>



<h3 id="installation">Installation</h3>

<p>The gedcomx-php library uses <a href="https://getcomposer.org">Composer</a> to manage dependencies. To install the gedcomx-php library, from your project root directory on a console command line, run the following command:</p>

<pre class="prettyprint"><code class=" hljs lasso">composer <span class="hljs-keyword">require</span> gedcomx/gedcomx<span class="hljs-attribute">-php</span></code></pre>

<p>You need to <code>require</code> the Composer autoloader in order to make use of the Composer installed libraries. Just add the following line to your bootstrap process:</p>



<pre class="prettyprint"><code class="language-php hljs "><span class="hljs-keyword">require</span> <span class="hljs-string">'vendor/autoload.php'</span>;</code></pre>



<h2 id="usage">Usage</h2>

<p>This section shows the specific programming steps using PHP for the following operations.</p>

<ul>
<li>FamilySearch Authentication</li>
<li>Read FamilySearch Person</li>
</ul>



<h3 id="familysearch-authentication">FamilySearch Authentication</h3>

<p>The FamilySearch API uses <a href="http://oauth.net/2/">OAuth2</a> to provide access to the API on behalf of a user. Users must authenticate on a FamilySearch hosted authorization page. For an overview of OAuth 2 authentication with FamilySearch, see the <a href="https://familysearch.org/developers/docs/guides/authentication">Authentication</a> guide.</p>

<p>Web apps must direct the user to a FamilySearch page which collects the user credentials, and the user acceptance of terms, then returns an authorization code that the app uses to request an access token.</p>

<ol>
<li>Redirect the user to the FamilySearch authorization page. <br>
<ul><li>The user is prompted to login or register.</li>
<li>The user approves your app to access FamilySearch data.</li>
<li>An authorization code is generated and the user is redirected back to your app to the URL you provided (redirect_uri).</li></ul></li>
<li>Use the <code>authenticateViaOAuth2AuthCode</code> function to exchange the authorization code for an access token. The authorization code is in a <code>code</code> query parameter in <code>$_GET['code']</code>.</li>
</ol>



<h4 id="authentication-sample-code">Authentication Sample Code</h4>

<p>Copy and paste the following sample code into a file you create named <code>familysearch-auth.php</code> in your PHP project directory.</p>



<pre class="prettyprint"><code class=" hljs xml"><span class="php"><span class="hljs-preprocessor">&lt;?php</span>
<span class="hljs-keyword">require</span> <span class="hljs-string">'vendor/autoload.php'</span>;
<span class="hljs-keyword">use</span> <span class="hljs-title">Gedcomx</span>\<span class="hljs-title">Rs</span>\<span class="hljs-title">Client</span>\<span class="hljs-title">StateFactory</span>;
<span class="hljs-keyword">use</span> <span class="hljs-title">Gedcomx</span>\<span class="hljs-title">Rs</span>\<span class="hljs-title">Client</span>\<span class="hljs-title">Rel</span>;
<span class="hljs-keyword">use</span> <span class="hljs-title">Guzzle</span>\<span class="hljs-title">Http</span>\<span class="hljs-title">Message</span>\<span class="hljs-title">Request</span>;

<span class="hljs-comment">// Your app key goes here</span>
define(<span class="hljs-string">"CLIENT_ID"</span>,       <span class="hljs-string">"your-app-key-goes-here"</span>); 

<span class="hljs-comment">// The REDIRECT_URI should point to this PHP file. The redirect URI must be registered with your app key.</span>
define(<span class="hljs-string">"REDIRECT_URI"</span>,    <span class="hljs-string">"http://localhost:5000/familysearch-auth.php"</span>); 

<span class="hljs-comment">// This configuration uses the Sandbox system.</span>
define(<span class="hljs-string">"TREE_DISCOVERY"</span>,   <span class="hljs-string">"https://sandbox.familysearch.org/platform/collections/tree"</span>);

<span class="hljs-keyword">if</span> (!<span class="hljs-keyword">isset</span>(<span class="hljs-variable">$_GET</span>[<span class="hljs-string">'code'</span>])) {
  <span class="hljs-comment">// Check to make sure the CLIENT_ID has been configured above (Line 8).</span>
  <span class="hljs-keyword">if</span> (CLIENT_ID == <span class="hljs-string">"your-app-key-goes-here"</span>) {
    <span class="hljs-keyword">echo</span> <span class="hljs-string">&lt;&lt;&lt;HTML
      &lt;html&gt;&lt;body&gt;&lt;p&gt;Your sample code isn't configured yet. Please do the following: &lt;ul&gt;&lt;li&gt;If you have not yet obtained an app key, register for an app key &lt;a href="https://familysearchcommunity.force.com/Developer/FSDev_CommunitiesCustomLogin?startURL=%2FFSDev_MyDevHomePage"&gt;here&lt;/a&gt;.&lt;/li&gt;&lt;li&gt;Copy and paste your app key in the configuration for the CLIENT_ID constant (line 8 of familysearch-auth.php).&lt;/li&gt;&lt;li&gt;Add the following Redirect URI to your app configuration: http://localhost:5000/familysearch-auth.php&lt;/li&gt;&lt;/ul&gt;&lt;/body&gt;&lt;/html&gt;
HTML;</span>

  } <span class="hljs-keyword">else</span> {
    <span class="hljs-comment">// Step 1: Redirect user to authorization page</span>
    <span class="hljs-variable">$authURI</span> = getAuthorizationURI(CLIENT_ID, REDIRECT_URI);
    redirectTo(<span class="hljs-variable">$authURI</span>);    
  }

} <span class="hljs-keyword">else</span> {
  <span class="hljs-comment">// Currently responding to request at http://localhost:5000/familysearch-auth.php?code=54-56-LONG-CODE-75</span>
  <span class="hljs-comment">// Step 2: Exchange code for access token</span>
  <span class="hljs-variable">$accessToken</span> = getAccessToken(<span class="hljs-variable">$_GET</span>[<span class="hljs-string">'code'</span>], CLIENT_ID, REDIRECT_URI);

  <span class="hljs-comment">// Put the access token into a session variable for later use </span>
  session_start();
  <span class="hljs-variable">$_SESSION</span>[<span class="hljs-string">'fs_access_token'</span>] = <span class="hljs-variable">$accessToken</span>;

  <span class="hljs-comment">// Success!</span>
    <span class="hljs-keyword">echo</span> <span class="hljs-string">&lt;&lt;&lt;HTML
&lt;html&gt;&lt;body&gt;&lt;p&gt;Congratulations! You have an access token: {$accessToken} &lt;/p&gt;&lt;p&gt;This is saved in \$_SESSION['fs_access_token'].&lt;/p&gt;&lt;p&gt;Now, create your read-person.php file.&lt;/p&gt;&lt;p&gt;After you have updated it, visit your &lt;a href="read-person.php"&gt;read-person.php&lt;/a&gt;.&lt;/p&gt;&lt;/body&gt;&lt;/html&gt;
HTML;</span>
    <span class="hljs-keyword">exit</span>;
}

<span class="hljs-comment">/**
 * Send the Location header to the browser with the 
 * appropriate status code to redirect the user's browser.
 */</span>
<span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">redirectTo</span><span class="hljs-params">(<span class="hljs-variable">$url</span>,<span class="hljs-variable">$status</span> = <span class="hljs-number">302</span>)</span>
{</span>
  header(<span class="hljs-string">'Location: '</span>.<span class="hljs-variable">$url</span>, <span class="hljs-keyword">true</span>, <span class="hljs-variable">$status</span>);
  <span class="hljs-keyword">exit</span>;
}

<span class="hljs-comment">/**
 * Builds the URI to which you will send your user.
 *
 *<span class="hljs-phpdoc"> @param</span>: $clientId - this is the app key associated with your app
 *<span class="hljs-phpdoc"> @param</span>: $redirectURL - for this example, it should be set to the location of this file
 */</span>
<span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">getAuthorizationURI</span><span class="hljs-params">(<span class="hljs-variable">$clientId</span>, <span class="hljs-variable">$redirectURL</span>)</span>
{</span>
  <span class="hljs-variable">$stateFactory</span> = <span class="hljs-keyword">new</span> StateFactory();
  <span class="hljs-comment">// Read system configuration information to discover the Authorization URI location.</span>
  <span class="hljs-variable">$treeState</span> = <span class="hljs-variable">$stateFactory</span>
    -&gt;newCollectionState(TREE_DISCOVERY);

  <span class="hljs-comment">// Pull the Authorization URI out of the discovery document.</span>
  <span class="hljs-variable">$authorizeURI</span> = <span class="hljs-variable">$treeState</span>-&gt;getLink(Rel::OAUTH2_AUTHORIZE)-&gt;getHref();

  <span class="hljs-comment">// Get the Guzzle client for the purpose of constructing a URI.</span>
  <span class="hljs-variable">$request</span> = <span class="hljs-variable">$treeState</span>-&gt;getClient()-&gt;createRequest(Request::GET, <span class="hljs-variable">$authorizeURI</span>);

  <span class="hljs-comment">// Add query parameters to the URI. This will automatically escape the parameter values correctly.</span>
    <span class="hljs-variable">$query</span> = <span class="hljs-variable">$request</span>-&gt;getQuery();
    <span class="hljs-variable">$query</span>-&gt;add(<span class="hljs-string">'response_type'</span>, <span class="hljs-string">'code'</span>);
    <span class="hljs-variable">$query</span>-&gt;add(<span class="hljs-string">'client_id'</span>, <span class="hljs-variable">$clientId</span>);
    <span class="hljs-variable">$query</span>-&gt;add(<span class="hljs-string">'redirect_uri'</span>, <span class="hljs-variable">$redirectURL</span>);

  <span class="hljs-comment">// return the complete URI</span>
  <span class="hljs-keyword">return</span> <span class="hljs-variable">$request</span>-&gt;getUrl();
}

<span class="hljs-comment">/**
 * Exchange the authorization code for an access token.
 * 
 *<span class="hljs-phpdoc"> @param</span>: $authCode - this is the `code` parameter passed to your redirect URI. 
 *<span class="hljs-phpdoc"> @param</span>: $clientId - this is the app key associated with your app
 *<span class="hljs-phpdoc"> @param</span>: $redirectURL - for this example, it should be set to the location of this file
 */</span>
<span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">getAccessToken</span><span class="hljs-params">(<span class="hljs-variable">$authCode</span>,<span class="hljs-variable">$clientId</span>,<span class="hljs-variable">$redirectURL</span>)</span>
{</span>
  <span class="hljs-variable">$stateFactory</span> = <span class="hljs-keyword">new</span> StateFactory();

  <span class="hljs-comment">// Read system configuration information to discover the Token endpoint.</span>
  <span class="hljs-variable">$treeState</span> = <span class="hljs-variable">$stateFactory</span>
    -&gt;newCollectionState(TREE_DISCOVERY);

  <span class="hljs-comment">// Make the request to exchange authorization code for access token.</span>
  <span class="hljs-keyword">return</span> <span class="hljs-variable">$treeState</span>-&gt;authenticateViaOAuth2AuthCode(<span class="hljs-variable">$authCode</span>,<span class="hljs-variable">$redirectURL</span>,<span class="hljs-variable">$clientId</span>)-&gt;getAccessToken();
}

<span class="hljs-preprocessor">?&gt;</span></span></code></pre>



<h4 id="configure-the-code">Configure the Code</h4>

<p><strong>Important!</strong> Your sample code must be configured.</p>

<ul>
<li>Login to the FamilySearch developer site, and add <code>http://localhost:5000/familysearch-auth.php</code> as a Redirect URI to your registered FamilySearch app.</li>
<li>Copy and paste your app key as the value of the CLIENT_ID constant (line 8 of familysearch-auth.php).</li>
</ul>



<h4 id="start-the-web-server">Start the Web Server</h4>

<p>To serve the code in this file, start the <a href="http://php.net/manual/en/features.commandline.webserver.php">PHP built-in web server</a> by running the following command on a command line from the root directory of your project:</p>



<pre class="prettyprint"><code class=" hljs css"><span class="hljs-tag">php</span> <span class="hljs-tag">-S</span> <span class="hljs-tag">localhost</span><span class="hljs-pseudo">:5000</span></code></pre>



<h4 id="test-the-code">Test the Code</h4>

<p>To test the code you just created, visit the page at <a href="http://localhost:5000/familysearch-auth.php">http://localhost:5000/familysearch-auth.php</a></p>

<p>You should be directed to a sign in page. Sign in with your sandbox user name and password.</p>

<p>The app obtains an access token which is saved in a session variable named <code>$_SESSION['fs_access_token']</code> </p>



<h3 id="read-familysearch-person">Read FamilySearch Person</h3>

<p>Now that you have acquired an access token, you can use it to call the API on behalf of the user. </p>

<ol>
<li>Read a FamilySearch person using the PHP SDK <code>readPersonById</code> function. </li>
<li>Display the person information in a web page.</li>
</ol>



<h4 id="read-person-sample-code">Read Person Sample Code</h4>

<p>Copy and paste the following sample code into a file you create named <code>read-person.php</code> in your PHP project directory. </p>



<pre class="prettyprint"><code class=" hljs handlebars"><span class="xml"><span class="php"><span class="hljs-preprocessor">&lt;?php</span>
<span class="hljs-keyword">require</span> <span class="hljs-string">'vendor/autoload.php'</span>;
session_start();
<span class="hljs-keyword">use</span> <span class="hljs-title">Gedcomx</span>\<span class="hljs-title">Extensions</span>\<span class="hljs-title">FamilySearch</span>\<span class="hljs-title">Rs</span>\<span class="hljs-title">Client</span>\<span class="hljs-title">FamilyTree</span>\<span class="hljs-title">FamilyTreeStateFactory</span>;
<span class="hljs-keyword">use</span> <span class="hljs-title">Gedcomx</span>\<span class="hljs-title">Rs</span>\<span class="hljs-title">Client</span>\<span class="hljs-title">PersonState</span>;
<span class="hljs-keyword">use</span> <span class="hljs-title">Gedcomx</span>\<span class="hljs-title">Conclusion</span>\<span class="hljs-title">Person</span>;

<span class="hljs-variable">$personId</span> = <span class="hljs-string">"KW4V-6T4"</span>; <span class="hljs-comment">// John Hannon</span>

<span class="hljs-keyword">if</span>(<span class="hljs-keyword">isset</span>(<span class="hljs-variable">$_SESSION</span>[<span class="hljs-string">'fs_access_token'</span>])){
  <span class="hljs-variable">$accessToken</span> = <span class="hljs-variable">$_SESSION</span>[<span class="hljs-string">'fs_access_token'</span>];

  <span class="hljs-variable">$stateFactory</span> = <span class="hljs-keyword">new</span> FamilyTreeStateFactory();
  <span class="hljs-variable">$personState</span> = <span class="hljs-variable">$stateFactory</span>
    -&gt;newCollectionState(<span class="hljs-string">"https://sandbox.familysearch.org/platform/collections/tree"</span>) <span class="hljs-comment">//read the collection</span>
      -&gt;authenticateWithAccessToken(<span class="hljs-variable">$accessToken</span>) <span class="hljs-comment">//set the Access Token</span>
      -&gt;readPersonById(<span class="hljs-variable">$personId</span>); <span class="hljs-comment">//read the person</span>
  <span class="hljs-variable">$person</span> = <span class="hljs-variable">$personState</span>-&gt;getPerson();
  <span class="hljs-comment">// print_r($person);</span>
}<span class="hljs-keyword">else</span>{
  <span class="hljs-keyword">echo</span> <span class="hljs-string">"Error: No access token"</span>;
  <span class="hljs-keyword">exit</span>;
} 
<span class="hljs-preprocessor">?&gt;</span></span>
<span class="hljs-tag">&lt;<span class="hljs-title">html</span>&gt;</span>
  <span class="hljs-tag">&lt;<span class="hljs-title">head</span>&gt;</span>
    <span class="hljs-tag">&lt;<span class="hljs-title">title</span>&gt;</span>Read a Person with PHP<span class="hljs-tag">&lt;/<span class="hljs-title">title</span>&gt;</span>
  <span class="hljs-tag">&lt;/<span class="hljs-title">head</span>&gt;</span>
  <span class="hljs-tag">&lt;<span class="hljs-title">body</span>&gt;</span>
    <span class="hljs-tag">&lt;<span class="hljs-title">table</span>&gt;</span>
      <span class="hljs-tag">&lt;<span class="hljs-title">tr</span>&gt;</span>
        <span class="hljs-tag">&lt;<span class="hljs-title">th</span>&gt;</span>Field<span class="hljs-tag">&lt;/<span class="hljs-title">th</span>&gt;</span>
        <span class="hljs-tag">&lt;<span class="hljs-title">th</span>&gt;</span>Value<span class="hljs-tag">&lt;/<span class="hljs-title">th</span>&gt;</span>
      <span class="hljs-tag">&lt;/<span class="hljs-title">tr</span>&gt;</span>
      <span class="hljs-tag">&lt;<span class="hljs-title">tr</span>&gt;</span>
        <span class="hljs-tag">&lt;<span class="hljs-title">td</span>&gt;</span>Full Name:<span class="hljs-tag">&lt;/<span class="hljs-title">td</span>&gt;</span>
        <span class="hljs-tag">&lt;<span class="hljs-title">td</span>&gt;</span><span class="php"><span class="hljs-preprocessor">&lt;?</span>= <span class="hljs-variable">$person</span>-&gt;getDisplayExtension()-&gt;getName(); <span class="hljs-preprocessor">?&gt;</span></span><span class="hljs-tag">&lt;/<span class="hljs-title">td</span>&gt;</span>
      <span class="hljs-tag">&lt;/<span class="hljs-title">tr</span>&gt;</span>
      <span class="hljs-tag">&lt;<span class="hljs-title">tr</span>&gt;</span>
        <span class="hljs-tag">&lt;<span class="hljs-title">td</span>&gt;</span>Birth Date:<span class="hljs-tag">&lt;/<span class="hljs-title">td</span>&gt;</span>
        <span class="hljs-tag">&lt;<span class="hljs-title">td</span>&gt;</span><span class="php"><span class="hljs-preprocessor">&lt;?</span>= <span class="hljs-variable">$person</span>-&gt;getDisplayExtension()-&gt;getBirthDate(); <span class="hljs-preprocessor">?&gt;</span></span><span class="hljs-tag">&lt;/<span class="hljs-title">td</span>&gt;</span>
      <span class="hljs-tag">&lt;/<span class="hljs-title">tr</span>&gt;</span>
      <span class="hljs-tag">&lt;<span class="hljs-title">tr</span>&gt;</span>
        <span class="hljs-tag">&lt;<span class="hljs-title">td</span>&gt;</span>Death Date:<span class="hljs-tag">&lt;/<span class="hljs-title">td</span>&gt;</span>
        <span class="hljs-tag">&lt;<span class="hljs-title">td</span>&gt;</span><span class="php"><span class="hljs-preprocessor">&lt;?</span>= <span class="hljs-variable">$person</span>-&gt;getDisplayExtension()-&gt;getDeathDate(); <span class="hljs-preprocessor">?&gt;</span></span><span class="hljs-tag">&lt;/<span class="hljs-title">td</span>&gt;</span>
      <span class="hljs-tag">&lt;/<span class="hljs-title">tr</span>&gt;</span>
    <span class="hljs-tag">&lt;/<span class="hljs-title">table</span>&gt;</span>
  <span class="hljs-tag">&lt;/<span class="hljs-title">body</span>&gt;</span>
<span class="hljs-tag">&lt;/<span class="hljs-title">html</span>&gt;</span></span></code></pre>

<p>You can leave the default person ID provided in line 8, or get a person ID from your sandbox by logging in to <a href="https://sandbox.familysearch.org/tree">the FamilySearch sandbox</a> and viewing the person information of a person in your tree. Place the person ID of the person you want to read into line 8 as the value of <code>$personId</code></p>

<p>The person information should display when you visit the page at <a href="http://localhost:5000/read-person.php">http://localhost:5000/read-person.php</a></p>
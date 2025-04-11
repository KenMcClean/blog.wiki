11/04/2025

<p class="">Here's a building block that authenticates a Python script against the Atlassian Cloud stack.&nbsp;</p>
<p class="">Here is some documentation that you should read first: <a class="external-link" href="https://developer.atlassian.com/cloud/jira/platform/basic-auth-for-rest-apis/" rel="nofollow">https://developer.atlassian.com/cloud/jira/platform/basic-auth-for-rest-apis/</a>&nbsp;</p>
<p class="">Then generate an API token: <a class="external-link" href="https://id.atlassian.com/manage-profile/security/api-tokens" rel="nofollow">https://id.atlassian.com/manage-profile/security/api-tokens</a></p>
<p class="">Once you've authenticated, the Atlassian Stack is your oyster.</p>

<pre class=""><code class="language-python">import requests
from requests.auth import HTTPBasicAuth

cloud_url = "https://&lt;cloud_url&gt;.atlassian.net/rest/api/2/project"
# Example REST API endpoint

username = "&lt;your email&gt;"
api_token = "&lt;API token&gt;"
# Credentials

auth = HTTPBasicAuth(username, api_token)
#Convert credentials to auth token

headers = {
  "Accept": "application/json"
}


response = requests.request(
   "GET",
   cloud_url,
   headers=headers,
   auth=auth
)

print(response.text)
</code></pre>
&nbsp;

</div>
</div>
</div>
</div>]]>
<h5>Abstract</h5>
<p class="">Reddit provides no easy way by which a person might delete their posting or comment history. You can delete your account, but the <em>contents</em> of the account remain.</p>
<p class="">One imagines that this is by design, as Reddit's business model is predicated on both an influx of new content, and a historical record of past content.</p>
<p class="">I find this to be disagreeable, as sometimes I just want to wipe my account and start over again.&nbsp; So I wrote a bit of Python that does exactly that.

</p>

<h5>The Solution</h5>
<p class="">In a nutshell, here's how the script works:</p>

<ol class="">
 	<li>It borrows the cookie from an extant login session, stored in the browser. In this case I'm using Firefox.</li>
 	<li>It retrieves the account history of the user from Reddit. This isn't an API that returns nicely formatted JSON, but is instead an ugly HTML page.</li>
 	<li>It formats the HTML and parses it for comment or post IDs.&nbsp; Comment IDs start with <em>t1</em>, post IDs start with <em>t3</em>.</li>
 	<li>Using the list of conent IDs, it submits each of those IDs in turn to the Shreddit API endpoint. The API endpoint for each is the same, but the "operation" parameter changes.</li>
<li>It overwrites each comment with gibberish, before destroying it.</li>
 	<li>So long as there are items in the element_ids list, it loops and destroys.</li>
</ol>


In practice, Reddit's API is an ugly resource, and the script usually has to run a bunch of times in order to delete everything. It does work, though.  

```python
import requests
from bs4 import BeautifulSoup
import browser_cookie3
import time
import random
import string

# Fetch cookies from Firefox
firefox_cookies = browser_cookie3.firefox()

# Define the domain for which you need cookies
domain = ".reddit.com"

# Define the target Reddit username
reddit_username = ""

reddit_session_cookie = ""
csrf_token_cookie = ""

for cookie in firefox_cookies:
    if cookie.domain.__contains__("reddit"):
        if cookie.name == "reddit_session":
            reddit_session_cookie = cookie.value
    if cookie.name == "csrf_token":
        csrf_token_cookie = cookie.value

exp_cookie = f'reddit_session="{reddit_session_cookie}"; csrf_token={csrf_token_cookie};'

url = f'https://www.reddit.com/svc/shreddit/profiles/profile_overview-more-posts/new/?t=ALL&name={reddit_username}&feedLength=10000'
headers = {
    'Accept': 'text/vnd.reddit.hybrid+html, text/html;q=0.9',
    'Accept-Language': 'en-US,en;q=0.5',
    'Accept-Encoding': 'gzip, deflate, br, zstd',
    'Cookie': exp_cookie,
}

# Send an HTTP GET request to return the list of posts and comments
response = requests.get(url, headers=headers)

# Parse the HTML response with BeautifulSoup
soup = BeautifulSoup(response.text, 'html.parser')

# Find all elements with the thing-id attribute
elements = soup.find_all(attrs={'thing-id': True})


x = 0
while x <= 20:
    x += 1
    if elements:
        comment_ids = [element['thing-id'] for element in elements]

        while comment_ids:
            time.sleep(1)
            print(f"{len(comment_ids)} remaining.")

            comment_ids = set(comment_ids)
            comment_ids = list(comment_ids)

            url = 'https://www.reddit.com/svc/shreddit/graphql'
            headers = {
                'Accept': 'application/json',
                'Accept-Language': 'en-US,en;q=0.5',
                'Content-Type': 'application/json',
                'Cookie': exp_cookie,
            }

            for comment in comment_ids:

                length = random.randint(5, 25)  # Random length between 5 and 25
                characters = string.ascii_letters + string.digits  # All letters and digits
                random_string = ''.join(random.choice(characters) for _ in range(length))


                if comment.startswith("t1"):  # Comment
                    # Step 1: Overwrite the comment
                    overwrite_data = {
                        "operation": "UpdateComment",
                        "variables": {
                            "input": {
                                "commentId": comment,
                                "content": {"markdown": f"{random_string}"}
                            }
                        },
                        "csrf_token": csrf_token_cookie
                    }
                    overwrite_response = requests.post(url, headers=headers, json=overwrite_data)
                    print(f"Overwrite response for {comment}: {overwrite_response.json()}")

                    time.sleep(1)  # Delay between overwrite and delete

                    # Step 2: Delete the comment
                    delete_data = {
                        "operation": "DeleteComment",
                        "variables": {
                            "input": {
                                "commentId": comment
                            }
                        },
                        "csrf_token": csrf_token_cookie
                    }
                    delete_response = requests.post(url, headers=headers, json=delete_data)
                    print(f"Delete response for {comment}: {delete_response.json()}")
                    comment_ids.remove(comment)

                elif comment.startswith("t3"):  # Post
                    delete_data = {
                        "operation": "DeletePost",
                        "variables": {
                            "input": {
                                "postId": comment
                            }
                        },
                        "csrf_token": csrf_token_cookie
                    }
                    delete_response = requests.post(url, headers=headers, json=delete_data)
                    print(f"Delete response for {comment}: {delete_response.json()}")
                    comment_ids.remove(comment)
    else:
        print("Reached the end of the content.")
```
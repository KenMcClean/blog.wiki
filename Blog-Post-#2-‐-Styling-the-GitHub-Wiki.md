12/04/2025
#GithubWiki #GeneralDiscussion

# Motivation

There are two primary tasks involved in moving my blog from hosted Wordpress to Github.   First, the need to come to grips with the style limitations of Github and Markdown as a formatting mode.  Second, the task of actually pulling relevant content out of the XML export from Dreamhost.  

This blog post focuses on the former challenge.  How do I organize blog content on a platform that isn't designed to be a blog?   

I could simply toss everything into the general Jira or Confluence repositories, and call it a day.  However, there is a element of discourse (or at least exposition) to my blog posts, and I'd like to keep that.   Without some form of categorization and organization, the utility of anything I post would be lost.

I wanted to create a hierarchy of categorized sections, with nested sections within those. For example, I wanted a primary Confluence section, and nested within that I wanted Confluence Cloud and Confluence Server sections.   It proved to be more challenging than I imagined.

# Collapsible Sections

Github Wiki supports both Markdown and **very basic** HTML.  It supports other formats, such as RDoc, but I have no familiarity with those.   So between the most crude HTML, and Markdown, I had to figure out a filing system.

The core of my filing system is the "details" method in Markdown.  It creates collapsible sections within the wiki, and looks like this:

<details>
<summary>Section Title</summary>
Nested content
</details>

The code looks like this:

```markdown
<details>
<summary>Section Title</summary>
Nested content
</details>
```

# Nested Collapsible Sections

Nested details sections are supported, but with some severe limitations.   Here's an example of a nested details panel:


<details>
<summary>First Section</summary>
Nested content
<details>
<summary>Nested Section</summary>
Second-level nested content
</details>
</details>

```markdown
<details>
<summary>First Section</summary>
Nested content
<details>
<summary>Nested Section</summary>
Second-level nested content
</details>
</details>
```

The little arrow icon on the left is the problem, here. It's not optional, and it's _always_ fully-left justified. Ideally I'd be able to indent each nested section compared to its parent, but that truly does not seem possible.   So what else could I do to differentiate the nested sections?

# Differentiating the Sections
In addition to ignoring my efforts to indent the arrow icons, Github wiki strips out any styles that indent content relating to the details or summary. For example, it strips out or ignores most inline styles, like the style="width: 40px" or any attempt at custom spacing using <span> tricks. 

What we _can_ do, however, is use non-breaking characters to indent content.  Non-breaking characters are essentially whitespace. Example:

```markdown
&nbsp;&nbsp;&nbsp;&nbsp;└─
```

So if we use it in a details subsection, it looks like this:
<details>
<summary><b>Jira Server/Datacentre</b></summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─ <a href = "https://github.com/KenMcClean/blog/wiki/Calculate-the-storage-usage-of-a-Jira-DC-Project-or-Individual-Issue">Calculate the Size of Attachments in a Jira Project or Issue</a><br>
</details>

The code looks like this:

```markdown
<details>
<summary><b>Jira Server/Datacentre</b></summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─ <a href = "https://github.com/KenMcClean/blog/wiki/Calculate-the-storage-usage-of-a-Jira-DC-Project-or-Individual-Issue">Calculate the Size of Attachments in a Jira Project or Issue</a><br>
</details>
```

By using the non-breaking characters and the tree-view icons, we at least provide some visual clue as to the state of the hierarchy.   The left-justified arrows are still an issue, but they're somewhat mitigated.






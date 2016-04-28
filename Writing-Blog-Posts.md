# How to Write Blog Posts

## Writing Blog Posts without Git

1. Copy the text of the [example post](https://raw.githubusercontent.com/pioneers/website/master/_posts/post-template.markdown).
2. Create a new file in the `_posts/` folder by clicking on the "New File" button [here](https://github.com/pioneers/website/tree/master/_posts) or by clicking [this link](https://github.com/pioneers/website/new/master/_posts). Alternately, if you already have a well-formatted blog post as a file on your computer, upload it by clicking the Upload File button.
2. Paste the text you copied in step 1 and edit the contents for your post (see post for details on using markdown).
3. Preview what your post would look like when rendered [here](http://tmpvar.com/markdown.html), or by clicking the Preview button on the page as you are editing. You will have to delete the first "---", second "---", and everything inbetween.
4. Rename your file with the correct date and title, emulating this format: yyyy-mm-dd-title-with-dashes.markdown
  - Note that the template post doesn't use this naming system to prevent it from showing up on the actual blog. You can use this method to store post drafts on the server without publishing them.
5. When you finish the post, or if you'd like to save your progress, scroll to the bottom of the page. Add a brief message describing your changes in the first text box, and select "Create a new branch for this commit and start a pull request." Click "Propose new file." On the next page, select "Create pull request."
6. If you don't see your new post on the website within a reasonable timeframe, pester someone with push access to the server to update the website. 😛 If you have push access, pull from the `pioneers` remote and push to the server.

## Writing Blog Posts with Git

1. Copy example post in `_posts/` folder.
2. Edit and rename your file as appropriate.
3. Submit a pull request.

## Resources
* [Kramdown Syntax](http://kramdown.gettalong.org/syntax.html)
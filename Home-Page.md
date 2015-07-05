## Editing the Home page:

The jumbo-tron on the homepage may be edited through the index.html file directly.

 In order to edit or create a new News/Events post on the homepage, a new markdown file must be added to the _posts directory. The file must have the name of the following format: `yyyy-mm-dd-filename.md`

These posts can be displayed as a short style post in which the entire content is displayed on the homepage or as a longer article which is displayed as a link on the homepage which provides the whole page article.

The markdown files for news/event posts utilize a YAML front matter block in order to provide information for the layout style and title or shortnews attribute depending on which type of post is being used.


### Short Post:              
`---`<br>
`layout: post`<br>
`shortnews: true`<br>
`---`

### Long Post:
`---`<br>
`layout: post`<br>
`title: "This is the title"`<br>
`---`

After the sub-header, the content of the post may be written below.
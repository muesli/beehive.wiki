Most of the hive currently seems to be down, See [Facebook bee setup problem](https://github.com/muesli/beehive/issues/264).
The post action now works with Facebook Pages.

## Post

The action posts to a Facebook Page.

- You can use html in your posts, it will get converted to text because Facebook can't handle html
- You can use `[NEWLINE]` in your text, which will be converted to a newline character after the html2text conversion


Two config values are needed.

### `page_id`

See: [How do I find my Facebook Page ID?](https://www.facebook.com/help/1503421039731588)

### `page_access_token`

Leave this blank, you will get a permanent page access token automatically generated.

But you can create a **page token** for your page in the [Graph API Explorer](https://developers.facebook.com/tools/explorer) with the Facebook App you needed to create (this token is valid for about one hour).

To [publish a post](https://developers.facebook.com/docs/pages/publishing#before-you-start) you'll need to allow the `pages_manage_posts` and `pages_read_engagement` permissions in your page token.
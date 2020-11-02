Most of the hive currently seems to be down, See [Facebook bee setup problem](https://github.com/muesli/beehive/issues/264).
The post action now works with Facebook Pages.

## Post

The action posts to a Facebook Page. Two config values are needed 

### `page_id`

See: [How do I find my Facebook Page ID?](https://www.facebook.com/help/1503421039731588)

### `page_access_token`

You can create a **page token** for your page in the [Graph API Explorer](https://developers.facebook.com/tools/explorer) with a Facebook App you need to create.

To [publish a post](https://developers.facebook.com/docs/pages/publishing#before-you-start) you'll need to allow the `pages_manage_posts` and `pages_read_engagement` permissions in your page token.
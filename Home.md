Welcome to the Whistle wiki!

`URL: https://whistle-hackohio.herokuapp.com/`

### API
`/login` - POST
`{ "username": "", "password": ""}`
`{ "token": "string token" }` - 201

***
`/ = /posts/0`
`/posts/<group_id>` - GET
`{ "posts": [ { text: String, author_id: String, author_name: String, rating: Int, id: Int}] 


***
`/post/<id>` - GET
`{ text: String, author_id: String, author_name: String, rating: Int, id: Int, comments: [{text: String, author_name, author_id: String, id: Int, rating: Int}]}"

***
`/user/<id>` - GET
`/user == yourself`
`{ token: String }`
`{ avatar: String, username: String, posts: [{ text: String, author_id: String, author_name: String, rating: Int, id: Int}], windows: [{group: Int, start_time: seconds, duration: seconds}]}`

***
`/post - POST`
`{ token, text, group }`
`{post_id}`, 200 

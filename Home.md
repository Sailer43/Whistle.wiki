Welcome to the Whistle wiki!

`URL: https://whistle-hackohio.herokuapp.com/`

### API
`/login` - POST
`{ "username": "", "password": ""}`
`{}` - 201

***
`/ = /posts/0`
`/posts/<group_id>` - GET
`{ "posts": [ { text: String, author_id: String, author_name: String, rating: Int, id: Int}] 


***
`/post/<id>` - GET
`{ text: String, author_id: String, author_name: String, rating: Int, id: String, comments: [{text: String, author_name, author_id: String, id: String, rating: Int}]}"

***
`/user/<id>` - GET
`/user == yourself`
`{}`
`{ avatar: String, username: String, posts: [{ text: String, author_id: String, author_name: String, rating: Int, id: String}], groups: [{id, name}], windows: [{group: String, start_time: seconds, duration: seconds, id: String}]}`

***
`/group/<id>`
`{ id, name}`

***
`/post - POST`
`{ text, window_id }`
`{post_id}`, 200 

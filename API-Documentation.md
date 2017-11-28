# API Document

## General REST API HTTP status codes 

200 - OK

400 - Bad Request

404 - Resource Not Found



## Insert Post
### POST Request
### URL: localhost:3000/insertPost
### Sample Request
{  "title" : "prachi",
    "text" : "do",
    "subreddit" : "sus",
    "imageurl" : "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wCEAAkGBxMTEhUTEhMWFRUXGBUXGBgVFRUXFRUYFhUWFxUVFxUYHSggGBolHRUVITEhJSkrLi4uFx8zODMtNygtLisBCgoKDg0OGxAQGy0lICY1Ly0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLf/AABEIALcBEwMBIgACEQEDEQH/xAAcAAACAwEBAQEAAAAAAAAAAAAEBQIDBgAHAQj/xAA7EAABAwMDAgQFAQUIAgMAAAABAAIRAwQhBRIxQVEGImFxEzKBkaGxFJLB0fAWIzNCUnLh8QdiFYKy/8QAGgEAAwEBAQEAAAAAAAAAAAAAAQIDBAAFBv/EACoRAAICAgIBBAEEAgMAAAAAAAABAhEDIRIxBBMiQVFhFDJx8LHBI0KB/9oADAMBAAIRAxEA"
}
### Sample Response
{
    "_id" : ObjectId("5a12940cabdb0313bc0909bc"),
    "title" : "prachi",
    "text" : "do",
    "subreddit" : "sus",
    "imageurl" : "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wCEAAkGBxMTEhUTEhMWFRUXGBUXGBgVFRUXFRUYFhUWFxUVFxUYHSggGBolHRUVITEhJSkrLi4uFx8zODMtNygtLisBCgoKDg0OGxAQGy0lICY1Ly0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLf/AABEIALcBEwMBIgACEQEDEQH/xAAcAAACAwEBAQEAAAAAAAAAAAAEBQIDBgAHAQj/xAA7EAABAwMDAgQFAQUIAgMAAAABAAIRAwQhBRIxQVEGImFxEzKBkaGxFJLB0fAWIzNCUnLh8QdiFYKy/8QAGgEAAwEBAQEAAAAAAAAAAAAAAQIDBAAFBv/EACoRAAICAgIBBAEEAgMAAAAAAAABAhEDIRIxBBMiQVFhFDJx8LHBI0KB/9oADAMBAAIRAxEA",
      "__v" : 0
}

## Get Posts
### GET Request
### Displays all the posts
### URL: localhost:3000/getPosts
### Sample Response
 [{ _id: 5a1d813164ac343af8edf17d,
    title: 'Distributed Operating Systems ',
    text: 'University of Florida',
    subreddit: 'CISE Department has this course.',
    imageurl: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ9ntCD1p2q9SoURJRnpI5_bRdGjzDH5h6gf2APLSaGSNf6XZGF3g',
    votes: 0,
    __v: 0 },

  { _id: 5a1d827e11d2fa3d047c54b3,
    title: 'sd',
    text: 'sds',
    subreddit: 'sdsd',
    imageurl: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTMw3yGIwtaTUvd5zL3bSinpvQuPIwGHX5OuyxdmqfaR1XcAJG3BA',
    votes: 0,
    __v: 0 },

  { _id: 5a1d843ecc5d9521fc0be0bb,
    title: 'prachi',
    text: 'prakash',
    subreddit: 'desai',
    imageurl: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRbpgzDZOskeIPfXiv8KmT9rHbhvtQk8ce0PKv2QLBEVDt_N--cQA',
    votes: 0,
    __v: 0 } ]

## Delete Posts
### DELETE Request
### URL:localhost:3000/deletePost
### Sample Response
#### One post has been deleted. After deleting, get post is called again to refresh the page and it posts all the posts which were not deleted.

[{ _id: 5a1d813164ac343af8edf17d,
    title: 'Distributed Operating Systems ',
    text: 'University of Florida',
    subreddit: 'CISE Department has this course.',
    imageurl: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ9ntCD1p2q9SoURJRnpI5_bRdGjzDH5h6gf2APLSaGSNf6XZGF3g',
    votes: 0,
    __v: 0 },

  { _id: 5a1d843ecc5d9521fc0be0bb,
    title: 'prachi',
    text: 'prakash',
    subreddit: 'desai',
    imageurl: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRbpgzDZOskeIPfXiv8KmT9rHbhvtQk8ce0PKv2QLBEVDt_N--cQA',
    votes: 5,
    __v: 0 } ]

## Get Posts from subreddit 
### GET Request
### URL: localhost:3000/getPostssub
### Sample Response

#### The post of the subreddit 'Random' is posted

{
    "_id" : ObjectId("5a00b74404caf74481f43d84"),
    "user_name" : "PPD",
    "title" : "Prachi",
    "text" : "Prakash",
    "total_votes" : 6,
    "subreddit_cat" : "Random"
}


## UpVote Posts
### POST Request
### URL: localhost:3000/upVote
### Sample Response
#### The number of votes, increases by 1 when a user upvotes a post.
{ _id: 5a1d813164ac343af8edf17d,
    title: 'Distributed Operating Systems ',
    text: 'University of Florida',
    subreddit: 'CISE Department has this course.',
    imageurl: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ9ntCD1p2q9SoURJRnpI5_bRdGjzDH5h6gf2APLSaGSNf6XZGF3g',
    votes: 1,
    __v: 0 }


## DownVote Posts
### POST Request
### URL: localhost:3000/downVote
### Sample Response
#### The number of votes, decreases by 1 when a user downvotes a post.
 { _id: 5a1d843ecc5d9521fc0be0bb,
    title: 'prachi',
    text: 'prakash',
    subreddit: 'desai',
    imageurl: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRbpgzDZOskeIPfXiv8KmT9rHbhvtQk8ce0PKv2QLBEVDt_N--cQA',
    votes: 4,
    __v: 0 }

## Insert Comments 
### POST Request
### URL: localhost:3000/insertComment
### Sample Response
#### Comments for the post are inserted using the post ID.
 { _id: '',
        postid: '5a1d843ecc5d9521fc0be0bb',
        user_name: 'prachi',
        comment: 'Prachi is working with Himanshu and Akshay ' }

## Get Comments for Posts
### GET Request
### URL: localhost:3000/getComments
### Sample Response
#### Gets all the comments posts till now for the post.
[{
    "_id" : ObjectId("5a1d86e1cc5d9521fc0be0bf"),
    "postid" : "5a1d843ecc5d9521fc0be0bb",
    "user_name" : "prachi",
    "comment" : "Prachi is working with himanshu and akshay ",
    "__v" : 0
},

{
    "_id" : ObjectId("5a1d86c8cc5d9521fc0be0bc"),
    "postid" : "5a1d843ecc5d9521fc0be0bb",
    "user_name" : "prachi",
    "comment" : "This is prachi ",
    "__v" : 0
},

{
    "_id" : ObjectId("5a1d86d0cc5d9521fc0be0bd"),
    "postid" : "5a1d843ecc5d9521fc0be0bb",
    "user_name" : "prachi",
    "comment" : "More to Prachi",
    "__v" : 0
}]


## Login
### POST Request
### URL: localhost:3000/authenticate

### Sample Response
#### It will allow the user to sign in if it is already available in the database. 

## Create User
### POST Request
### URL: localhost:3000/register

### Sample Response
#### If the user is not available in the database, Sign Up options is used to register. The user name, password and the email address is asked to input into the database. Passwords are stored hashed for security purpose
 
[{
    "_id" : ObjectId("5a1cbae0434bfb25b445bd60"),
    "username" : "prachi",
    "password" : "$2a$10$F3PxPm8AjzcgTpfBeWe5e.N/GdA0qe3VABtBPAyZsZsKvPNFAiD5G",
    "email" : "prachipdesai@ufl.edu",
    "__v" : 0
},

{
    "_id" : ObjectId("5a1d9844cc5d9521fc0be0c0"),
    "username" : "akshay",
    "password" : "$2a$10$yg.ARHT0y/iuyA2FBkrJheOI1ae6WZgPQ6PDqX7ziZRSXrYiMXrKG",
    "email" : "akshayrawat@ufl.edu",
    "__v" : 0
},

{
    "_id" : ObjectId("5a1d9852cc5d9521fc0be0c1"),
    "username" : "himanshu",
    "password" : "$2a$10$qW/XLidDqTUuuzsOetjOSOLTeoP6WE5bQW9wU9lSMwqA7VBELpK9W",
    "email" : "thimansh@ufl.edu",
    "__v" : 0
}]


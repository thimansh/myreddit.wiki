# API Document

## General REST API HTTP status codes 

200 - OK

400 - Bad Request

401 - Unauthorized

403 - Forbidden

404 - Resource Not Found



## Insert Post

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

### Sample Response
One post has been deleted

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
    votes: 0,
    __v: 0 } ]

## Get Posts from subreddit 

### Sample Response

The post of the subreddit 'Random' is posted

{
    "_id" : ObjectId("5a00b74404caf74481f43d84"),
    "user_name" : "PPD",
    "title" : "Prachi",
    "text" : "Prakash",
    "total_votes" : 6,
    "subreddit_cat" : "Random"
}


## UpVote Posts
### Sample Request
### Sample Response


## DownVote Posts
### Sample Request
### Sample Response


## Get Comments for Posts


### Sample Response


## Insert Comments 
### Sample Request
### Sample Response


## Get Posts By ID 
### Sample Request
### Sample Response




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
### Sample Request
### Sample Response

## Delete Posts
### Sample Request
### Sample Response

## Delete Posts
### Sample Request
### Sample Response

## Get Posts from subreddit 
### Sample Request
### Sample Response


## UpVote Posts
### Sample Request
### Sample Response


## DownVote Posts
### Sample Request
### Sample Response


## Get Comments for Posts
### Sample Request
### Sample Response


## Insert Comments 
### Sample Request
### Sample Response


## Get Posts By ID 
### Sample Request
### Sample Response




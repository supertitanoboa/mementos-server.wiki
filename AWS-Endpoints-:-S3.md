# AWS Endpoints - S3

### /s3
##### GET 
 * A GET request to this endpoint will return a uniquely generated signed URL that the client will then be able to use to make a PUT request to Amazon S3 to upload a piece of content within a moment.  The server generates a uuid for each piece of content uploaded to S3 which our signed URL uses as a key for our content.  The signed URL then has access to put an object into our specific bucket in Amazon S3. 

 * The response to a request made to this endpoint will include both this signed URL and a shorted URL, which is simply our Amazon bucket url + the uniquely generated key for the piece of content uploaded to S3.


1. Create a new S3 bucket, enable public access (uncheck `Block all public access`)
2. Set bucket's CORS configuration:
```
<?xml version="1.0" encoding="UTF-8"?>
<CORSConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
<CORSRule>
    <AllowedOrigin>*</AllowedOrigin>
    <AllowedMethod>POST</AllowedMethod>
    <AllowedMethod>GET</AllowedMethod>
    <AllowedMethod>PUT</AllowedMethod>
    <AllowedMethod>DELETE</AllowedMethod>
    <AllowedMethod>HEAD</AllowedMethod>
    <AllowedHeader>*</AllowedHeader>
</CORSRule>
</CORSConfiguration>
```

3. Go to IAM
4. Create new user, enable programmatic access. Keep the access key and the secret.
5. Create and attach the policy to the user:
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:PutObjectAcl"
            ],
            "Resource": "arn:aws:s3:::<your-bucket-name>/*"
        }
    ]
}
```

Done!

Now set the environment variables (for local demo in `docker-compose.full.yml`:
```
AWS_ACCESS_KEY_ID:  <access key from step 4>
AWS_SECRET_ACCESS_KEY: <secret from step 4>
S3_BUCKET: <bucketname>
S3_REGION: <region_name>
```

Now sorry-cypress will start uploading the screenshots to the bucket you've just created using [https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/S3.html](s3.getSignedUrl).

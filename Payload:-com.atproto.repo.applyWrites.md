payload for com.atproto.repo.applyWrites
├── "repo": String "did:plc:example"
├── "validate": bool true
└── "writes":
    └── (int) # of write in sequence 0, 1, 2, ..., {n number of writes}
        ├── "$type": String "com.atproto.repo.applyWrites#create"
        ├── "collection": String "app.bsky.feed.post"
        ├── "rkey": String "Example rkey..."
        └── "value":
            ├── "text": String "This is a string of text to go with this post"
            ├── "$type": String "app.bsky.feed.post"
            ├── "createdAt": String "2024-12-23T22:12:31.012Z"
            ├── "embed":
            │   ├── "$type": String "app.bsky.embed.images"
            │   ├── "images":
            │   └── (int) # of image in sequence 0, 1, 2, ..., {n number of images}
            │       ├── "alt" String "This is the alt text for this image"
            │       ├── "aspectRatio":
            │       │   ├── "height": int 1024
            │       │   └── "width": int 1024
            │       └── "image":
            │           ├── "$type": String "blob"
            │           ├── "mimeType": String "image/jpeg"
            │           ├── "size": int of bytes for file size
            │           └── "$link": string blob link aquired from uploadBlob()
            └── "langs": Array of Strings ["en", ..., {n languages provided}]
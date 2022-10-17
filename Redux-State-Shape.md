```
session: {
        user: {
            id, firstName, lastName, username, email, password, previewImageUrl
        },
    },
    images: {
        allImages: [
            [imageId]: {
                id, userId, title, previewImageUrl
            },
        ],
        imageDetails: {
            id, userId, title, description, previewImageUrl
            User: { id, firstName, lastName,  previewImageUrl },
        },
    },
    comments: {
        image: {
            [commentId]: {
                id, imageId, userId, body,
                User: { id, firstName, lastName, username, previewImageUrl },
                Image: { id, imageId, previewImageUrl },
            },
        },
    },
    likes: {
        image: {
            [likeId]: {
                id,
                User: { id, firstName, lastName, username },
                Image: { id, imageId },
            },
        },
    },
};
```
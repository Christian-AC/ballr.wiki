```
store = {
    session: {},
    userAlbums: {
        albumId: {
            albumData,
            images: {
                imageId: {
                    imageData,
                    user: {userData of whoever uploaded image}
                }
            },
            optionalOrderedList: []
        },
    singleImage: {
            imageData,
            user: {userData of whoever uploaded image},
            optionalOrderedList: []
        },
    allImages: [array of images for the splash page potentially]
}
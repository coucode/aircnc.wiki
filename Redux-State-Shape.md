```
store = {
  session: {
    user: {
      userData (if logged in)
    }
  },
  spots: {
    spotId: {
      spotData, 
      // if getting spot by id Images and Owner are included
      Images: { 
        imageData
      },
      Owner: {
        ownerData
      }
    }
  },
  reviews: {
    reviewId: {
      reviewData,
      User: {userData for the review author}
    }
  }
}
```
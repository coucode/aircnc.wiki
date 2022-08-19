```
store = {
  session: {},
  spots: {
    spotId: {
      spotData,
      reviews: {
        reviewId: {
          reviewData,
          user: { userData for the reviewer }
        }
      }
    }
  },
  reviews: {
    reviewId: {
      reviewData,
      user: { userData for the reviewer },
      spot: { spotData for the spot },
      images: { imageData for the spot by the reviewer }
    }
  }, 
  bookings: {
    spotId: {
      bookingData
    }
  }
}

```
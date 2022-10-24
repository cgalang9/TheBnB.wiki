`
store = {
  session: {},
  spots: {
    [spotId]: {
      spotData,
    },
  },
  currentSpot: {
    spotData,
    SpotImages: [imagesData],
    Owner: {
      ownerData
    }
  },
  reviews: {
    reviewData,
      User: {
        userData
      },
      Spot: { 
        spotData 
      },
      ReviewImages: [reviewImagesData],
     },
  currentSpotReviews: {
    currentSpotReviewsData,
      User: {
        userData
      },
      ReviewImages: [reviewImagesData],
     },
  booking: { 
    bookingData,
    Spot: { 
     spotData 
    }
  }
};
`

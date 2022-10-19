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
    Reviews: {[
      reviewData,
      User: {
        userData,
      },
      ReviewImages: [imagesData],
    ]}
     }
};
`

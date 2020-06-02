This page documents the workflow for a user that requests the factcheck of a tweet. This requires the GW to orchestrate several calls between the front-end (FE), SOMA and ContentCollector (CC), as described below.

1. User rates a tweet and checks on the "request fact-check" checkbox
2. The FE, sends a notification to the GW
3. The GW
    1.  sends the review to CC for storage (this already works)
        
        ``` restclient
        POST http://host/cc/api/v1/user/accuracy-review
        
        {
          "context": "http://schema.org",
          "type": "CoinformUserReview",
          "url": "http://coinform.eu/dtrump/20200213T150605",
          "author": {...},
          "text": "The Tweet/sentence/claim/article/credibility is wrong, as the supporting/refuting website shows",
          "name": "string",
          "supportingItem": [],
          "reviewAspect": "accuracy",
          "reviewRating": { ... },
          "itemReviewed": {
            "context": "http://coinform.eu",
            "type": "Tweet",
            "url": "https://twitter.com/realDonaldTrump/status/1181172459325800448"
          },
          "dateCreated": "2020-06-02T15:35:24.110Z",
          "requestFactCheck": true
        }
        ```
        
        -   ?remember the response `url`, which will be needed later on?
    2.  sends a request to SOMA when `requestFactCheck == true` if necessary:
        -   **optional** check whether we [already requested a fact-check for the url](https://co-inform.github.io/claim-cred-api/#/planned/getUserAccuracyReviews)
            
            ```restclient
            GET http://host/cc/api/v1/user/accuracy-review?factCheckRequested=true&itemReviewed.url=https://twitter.com/realDonaldTrump/status/1181172459325800448
            ```
            
            -   This will return a list of previously recorded reviews for the given tweet for which we have recorded that we have previously sent a request to SOMA. If non-empty, the GW may decide not to send the request again.
        -   send request to SOMA endpoint
        -   if request sent successfully, call the new CC [recordRequest endpoint](https://co-inform.github.io/claim-cred-api/#/planned/postFactcheckerRecordRequest) to update the records
            
            ```
            POST http://host/cc/api/v1/factchecker/recordRequest
            
            {
              "factcheckers": [
                {
                  "type": "Organization",
                  "name": "Truly-media",
                  "url": "http://truly.media"
                }
              ],
              "itemToReview": {
                "type": "SocialMediaPost",
                "url": "https://twitter.com/realDonaldTrump/status/1181172459325800448"
              }
            }
            ```
            
            -   in the DB, the CC will add a field `factCheckRequested` with the current datetime to all the user reviews that requested a fact-check for this URL

4.   this completes the workflow for storing a user review with factcheck request
5.   At a later time SOMA will send its response to the GW, which will forward it to the [new CC endpoint](https://co-inform.github.io/claim-cred-api/#/planned/postFactcheckerAccuracyReview)
    
    ```restclient
    POST http://host/cc/api/v1/factchecker/review
    
    {
      "context": "http://schema.org",
      "type": "Review",
      "url": "http://truly.media/path/to/resource/for/this/review?", -> This is not a public URL, you are aware of this, right?
      "author": {
        "type": "Organization",
        "url": "http://truly.media",
        "name": "Truly-media"
      },
      "text": "The Tweet is accurate/inaccurate because ...",
      "name": "accurate", 
      "reviewAspect": "accuracy", 
      "reviewRating": {
        "context": "http://schema.org",
        "type": "Rating",
        "ratingValue": "accurate", 
        "reviewAspect": "accuracy", 
        "reviewExplanation": "string" 
      },
      "itemReviewed": {
        "type": "SocialMediaPost",
        "url": "https://twitter.com/realDonaldTrump/status/1181172459325800448"
      },
      "dateCreated": "2020-05-08T10:16:29.130Z" 
    }
    ```
    
    -   the CC will verify the review and store it in the DB
    -   in the future the CC will
        -   provide a GET version to allow for searching the stored reviews, and/or
        -   provide a param for GET `user/accuracy-review` so it includes the stored fact-check review when retrieving a user review which requested the fact-check
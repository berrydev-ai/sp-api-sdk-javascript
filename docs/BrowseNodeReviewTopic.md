# TheSellingPartnerApiForCustomerFeedback.BrowseNodeReviewTopic

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**topic** | **String** | The name browse node review topic. | 
**browseNodeMetrics** | [**BrowseNodeReviewTopicMetrics**](BrowseNodeReviewTopicMetrics.md) | The percentage of browse node reviews that mention the topic, and the effect the topic has on the star rating. | 
**reviewSnippets** | **[String]** | A list of up to three snippets from reviews that contain the topic. This value is `null` if there aren't enough review snippets for the topic. | [optional] 
**subtopics** | [**[BrowseNodeSubtopic]**](BrowseNodeSubtopic.md) | A list of the five subtopics that occur most frequently. This value is `null` if there are no subtopics. | [optional] 



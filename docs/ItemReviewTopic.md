# TheSellingPartnerApiForCustomerFeedback.ItemReviewTopic

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**topic** | **String** | The name of the item review topic. | 
**asinMetrics** | [**ItemReviewTopicMetrics**](ItemReviewTopicMetrics.md) | The ASIN's review topic metrics. | 
**parentAsinMetrics** | [**ItemReviewTopicMetrics**](ItemReviewTopicMetrics.md) | The parent ASIN's review topic metrics. This value is `null` if there isn't enough topic data for the parent ASIN. | [optional] 
**browseNodeMetrics** | [**ItemReviewBrowseNodeMetrics**](ItemReviewBrowseNodeMetrics.md) | The browse node's review topic metrics. This value is `null` if there isn't enough topic data for the browse node. | [optional] 
**childAsinMetrics** | [**ChildAsinMetrics**](ChildAsinMetrics.md) | The review topic metrics for other child ASINs that have the same parent ASIN. This value is `null` if there isn't any child ASIN metric data. | [optional] 
**reviewSnippets** | **[String]** | A list of up to three snippets from reviews that contain the topic. This value is `null` if there aren't enough review snippets for the topic. | [optional] 
**subtopics** | [**[ItemReviewSubtopic]**](ItemReviewSubtopic.md) | A list of up to five top subtopics for the topic. The percentage of customer reviews that mention the subtopic determine the topic's placement in the list. This value is `null` if there are no subtopics. | [optional] 



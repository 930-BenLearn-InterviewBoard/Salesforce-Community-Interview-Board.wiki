Related Object:
* Question_Response_Rating__c

Called Apex Classes:
* (before insert) QuestionResponseRatingTriggerHandler : Updates the Total Votes and Upvotes fields located on the related Question Response based upon the Rating value
* (before update) QuestionResponseRatingTriggerHandler : Updates the Upvotes field located on the related Question Response based upon the Rating value
* (before delete) QuestionResponseRatingTriggerHandler : Updates the Total Votes and Upvotes fields located on the related Question Response based upon the Rating value

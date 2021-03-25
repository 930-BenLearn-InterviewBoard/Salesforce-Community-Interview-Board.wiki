Related Trigger:
* QuestionResponseRatingTrigger

Methods:
* deleteRating(List<Question_Response_Rating__c>)
> * When a rating is deleted, the associated Quesiton_Reponse__c is found and the Total_Votes__c and Upvotes__c fields are adjusted accordingly
* insertRating(List<Question_Response_Rating__c>)
> * When a rating is inserted, the associated Question_Response__c is found and the Total_Votes__c and Upvotes__c fields are adjusted accordingly
* updateRating(List<Question_Response_Rating__c>)
> * When a rating is updated, the associated Question_Response__c is found and the Total_Votes__c and Upvotes__c fields are adjusted accordingly

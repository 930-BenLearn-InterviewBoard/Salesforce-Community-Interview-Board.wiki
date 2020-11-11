Methods:
* getQuestionList
> * Parameters:
> > * categoryName
> > > *This is the primary tech to be queried.
> > * subCatName
> > > * This is the sub tech to be queried.
> *This function returns a list of all the questions associated with a category and sub category.
* getRelatedQuestions
> * Parameters:
> > * categoryName
> > > * This is the primary tech to be queried.
> > * subCatName
> > > * This is the sub tech to be queried.
> > *rejectedId
> > > * This is the ID currently selected, so it shouldn’t be listed as related.
> * This function returns a list of all the questions associated with a category and sub category, except for one’s matching the rejected ID (Which is the ID of the current question selected.)

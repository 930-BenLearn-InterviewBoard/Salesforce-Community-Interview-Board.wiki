Tests:
* Test():
> * This is the main test
> * Variables:
> > * questionBody
> > > *This is used to create questions
> > * Body
> > > * This is used to create a response
> * The comments inside of the code helps explain what each section of testing accomplishes, but here is a general walkthrough of the testing.
> > * Test the getQuestion method and see if it is what is expected.
> > * Add a response and then check to see if that response was added.
> > * Rate a response with an upvote
> > * Rate that same response with another upvote and make sure it is incremented appropriately.
> > * Rate that response with a downvote and check to see that it was decremented properly.
> > * Get a list of responses and make sure it is what is expected.
* makeData():
> * This is what sets up our dummy questions and responses.

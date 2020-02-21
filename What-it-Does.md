This library allows its users to perform a variety of useful date functions such as date add and date diff.  Unlike the functions built into the .NET framework, the functions provided by the WorkingWeek library base their calculations upon a user-defined working week.

The easiest way to explain the library is to give an example of it in use.  Imagine we have a contractor called "Bob" who works from 9:30am to 5:30pm on Monday, Tuesday and Wednesday and has an hour for lunch from 12:30pm to 1:30pm.  On Thursday he works from 9:30am until 11:00am, and on Friday he works from 2:30pm until 4:30pm.  He does not work on the weekend.

Bob's working week can be modelled easily in the WorkingWeek library.  Once we've modelled it, we can use the model to ask useful questions about Bob, such as:

 * How many hours will he work in February 2011?
 * If we have a job that should take 30 hours and Bob starts working on it today, when will it be done?
 * Will Bob work on 3rd March 2012 at 11:30?

* [Modelling a Week](modelling-a-week)
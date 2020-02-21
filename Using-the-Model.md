Using the model to ask useful questions is similarly very easy.  For example, we can determine if Bob works on a Saturday:

    // Does Bob work on Saturdays?
    if (week.IsWorking(DayOfWeek.Saturday))
    {
        System.Diagnostics.Debug.WriteLine("Bob works on Saturday");
    }
    else
    {
        System.Diagnostics.Debug.WriteLine("Bob does not work on Saturday");
    }

We can check if Bob will work on 2nd September 2010 at 10:30:

    // Will Bob work on 20100902 at 10:30?
    if (week.IsWorking(new DateTime(2010, 9, 2, 10, 30, 0))
    {
        System.Diagnostics.Debug.WriteLine("Bob works on 20100902");
    }
    else
    {
        System.Diagnostics.Debug.WriteLine("Bob does not work on 20100902");
    }

We can list all of the shifts Bob will work in September 2010:

    // List all of Bob's September 2010 shifts
    foreach (WorkingWeek.Shift shift in week.AscendingShifts(new DateTime(2010, 9, 1), new DateTime(2010, 10, 1)))
    {
        System.Diagnostics.Debug.WriteLine(shift.StartTime);
    }

We can find the number of hours Bob works each week:

    // Get Bob's weekly hours
    System.Diagnostics.Debug.WriteLine(week.Duration.ToString());

If Bob is given a 30-hour job to do on 7th July 2010, at 9:30, we can determine when he should have finished:

    // When will Bob finish his task?
    System.Diagnostics.Debug.WriteLine(week.DateAdd(new DateTime(2010, 7, 7, 9, 30, 0), TimeSpan.FromHours(30)));

If Bob is currently working on a job, and says he is due to finish by the 1st August 2011, we can tell how many hours he has left to work on it:

    // How many hours has Bob got left to work on his task?
    System.Diagnostics.Debug.WriteLine(week.DateDiff(DateTime.Now, new DateTime(2011, 8, 1)).TotalHours);
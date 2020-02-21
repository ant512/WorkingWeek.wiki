Modelling a week is simple.  Here is the model of Bob's working week:

    // Create Week object
    WorkingWeek.Week week = new WorkingWeek.Week();

    // Create shifts on Monday
    week.AddShift(DayOfWeek.Monday, 9, 30, 0, 0, TimeSpan.FromHours(3));
    week.AddShift(DayOfWeek.Monday, 13, 30, 0, 0, TimeSpan.FromHours(4));

    // Create shifts on Tuesday
    week.AddShift(DayOfWeek.Tuesday, 9, 30, 0, 0, TimeSpan.FromHours(3));
    week.AddShift(DayOfWeek.Tuesday, 13, 30, 0, 0, TimeSpan.FromHours(4));

    // Create shifts on Wednesday
    week.AddShift(DayOfWeek.Wednesday, 9, 30, 0, 0, TimeSpan.FromHours(3));
    week.AddShift(DayOfWeek.Wednesday, 13, 30, 0, 0, TimeSpan.FromHours(4));

    // Create shifts on Thursday
    week.AddShift(DayOfWeek.Thursday, 9, 30, 0, 0, new TimeSpan(2, 30, 0));

    // Create shifts on Friday
    week.AddShift(DayOfWeek.Friday, 14, 30, 0, 0, TimeSpan.FromHours(2));

We have successfully modelled Bob's working week.

[Using the Model](using-the-model)
To style the Karmadust Calendar you can create a `CalendarView.Style` object and set it to the right values. Then pass it to the calendar at any time like so:

```Swift
let myStyle = CalendarView.Style()
myStyle.cellBorderColor = UIColor.black
myStyle.cellBorderWidth = 2.0
// set more properties
self.calendarView.style = myStyle
```
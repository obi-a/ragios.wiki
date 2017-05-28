The Ragios web admin dashboard can be accessed from <a href="http://localhost:5041" title="http://localhost:5041">http://localhost:5041</a>. This should take you straight to the dashboard.

![](http://www.whisperservers.com/ragios/wp-content/uploads/2014/08/dashboard-no-monitor1.png)

If you have [authentication](http://www.whisperservers.com/ragios/api-authentication/) enabled you will be redirected to the login page. Login with the username and password you have set for the ragios admin user in the `ragios/config.rb` file.
![](http://www.whisperservers.com/ragios/wp-content/uploads/2014/08/login-page.png) 

**Creating A Monitor**
From the Dashboard click on the `Create Monitor` button, this will take you to the `Create Monitor` page. 
![](http://www.whisperservers.com/ragios/wp-content/uploads/2014/08/create-monitor1.png)
Fill out the form with properties of the monitor you want to create. 
![](http://www.whisperservers.com/ragios/wp-content/uploads/2014/08/fill-form.png)
Add any additional properties required for the monitor you want to create.
![](http://www.whisperservers.com/ragios/wp-content/uploads/2014/08/add-additional-properties.png)
Set the correct datatype and fill out the additional properties you have added.
![](http://www.whisperservers.com/ragios/wp-content/uploads/2014/08/new-added-properties.png)
You can also edit the monitor's properties directly in JSON.
![](http://www.whisperservers.com/ragios/wp-content/uploads/2014/08/properties-in-json.png)
After adding all the properties for the monitor, Click on the `Save Monitor` button to create the new monitor and add it the system.
![](http://www.whisperservers.com/ragios/wp-content/uploads/2014/08/save-monitor-button.png)
Clicking on the `Save Monitor` button creates and starts the monitor then takes you back to the Dashboard.

**The Dashboard**
The Dashboard contains a list of all the Monitors in the system, you will see the new monitor we just created listed on the Dashboard. Monitors are listed on the Dashboard ordered by their creation datetime.
![](http://www.whisperservers.com/ragios/wp-content/uploads/2014/08/dashboard-with-monitor.png)

**Manage a Monitor**
To edit, update, test, delete, stop, start a monitor, view and track its events, click on the monitor's id from the Dashboard. This will take you to the monitor's page for managing the monitor.
![](http://www.whisperservers.com/ragios/wp-content/uploads/2014/08/monitors-page.png)

The buttons: 
- Start Monitor - starts the monitor
- Stop Monitor - stops the monitor
- Test Monitor -  Runs the monitor's test
- Delete Monitor - Deletes the monitor.

**Updating a Monitor**
The monitor's properties are displayed in a JSON editor which can be edited directly inline
![](http://www.whisperservers.com/ragios/wp-content/uploads/2014/08/inline-editor.png)
or in form view
![](http://www.whisperservers.com/ragios/wp-content/uploads/2014/08/form-view.png)
or directly in JSON format in the code editor
![](http://www.whisperservers.com/ragios/wp-content/uploads/2014/08/code-view.png)

To update the monitor after editing it click on the `Save Monitor` button. This will save the changes and restart the monitor with the updated changes.

**All Events **
The `All Events` tab lists all the monitor's [events](http://www.whisperservers.com/ragios/events/). For monitor we just created, it has the `monitor.create` and `monitor.start` events, and the `monitor.test` event for the first test and another for the subsequent test.
![](http://www.whisperservers.com/ragios/wp-content/uploads/2014/08/all-events.png)

The `All Events` tab lists events that happened on the current day, if you want to load events from previous days or over any time period, you can adjust the `Start Date` - `End Date` datetime picker and click on `Refresh data`.
![](http://www.whisperservers.com/ragios/wp-content/uploads/2014/08/datetime-picker.png)

**Failures and Notifications**
When a test fails the `monitor.test` event of the failed test and the `monitor.notification` event of the failure notification is recorded.
![](http://www.whisperservers.com/ragios/wp-content/uploads/2014/08/failed-monitor-event.png)

**Notifications**
The notification event will also be displayed under the `Notifications` tab. 
![](http://www.whisperservers.com/ragios/wp-content/uploads/2014/08/notifications-failure-only.png)

The `Notifications` Tab lists all notifications for the monitor for the current day, you can adjust the `Start Date` - `End Date` datetime picker to view notifications for previous dates or within any datetime range.

**Failures**
The `Failures` Tab lists all failures for the monitor for the current day, and can be adjusted to display for any datetime.
![](http://www.whisperservers.com/ragios/wp-content/uploads/2014/08/failure-monitor.png)

**Errors**
Errors and exceptions from a monitor are displayed under the `Errors` tab.

**Managing, Viewing and Deleting Events**
To view or delete an event click on the event id. This will open a modal for viewing and deleting events.
![](http://www.whisperservers.com/ragios/wp-content/uploads/2014/12/view-event.png)

This dashboard is still a work in progress and will be updated continuously.
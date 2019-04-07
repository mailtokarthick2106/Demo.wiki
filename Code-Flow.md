
1)We build two service : User Authenticate service to authenticate and authorize the income request using JWT and Note Service to select, insert, update, delete a note.<br>
2)Service Gateway Service, User authentication service, Note service is registered in Service registry using Eureka Client.<br>
3)When logging in, user will be validated from user authenticate service and if sucess, it will return token and set it in local storage.In not success, then it will display error :"Please provide valid inputs" <br>
This token will be set in authorization object and send back for authorization when displaying dashboard page.<br>
4)We set the logged in user in local storage to pass the user id parameter.<br>
5)DashBoard will have two routers : to display the title and text and also to display the added title and text.<br>
6)when we click on title/text(note) card we will be navigating to edit popup page where we can save and delete the particular note.<br>
7)Clicking on header toggle bar will switch the page from view to category register page and clicking once agin will navigate it to List page.<br>
8)List page will segragate the state of the note with Not Started, Started, Completed status.<br>
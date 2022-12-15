# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

<html><head></head><body><div id="content"><div class="tabs "><nav class="tabs-navigation"><ul class="tabs-menu" role="tablist"><li class="tabs-menu-item json is-active" role="presentation"><span class="devtools-tab-line"></span></li></ul></nav></div></div><span class="devtools-tab-line"></span><span class="devtools-tab-line"></span><div id="json-panel" style="visibility: visible; height: 100%;" class="tab-panel-box" role="tabpanel" aria-labelledby="json-tab"><div class="tab-panel json"><div class="jsonPanelBox tab-panel-inner"><div class="toolbar"></div></div></div></div><div id="json-panel" style="visibility: visible; height: 100%;" class="tab-panel-box" role="tabpanel" aria-labelledby="json-tab"><div class="tab-panel json"><div class="jsonPanelBox tab-panel-inner"><div class="toolbar"><div class="devtools-separator"></div><div class="devtools-searchbox"><input class="searchBox devtools-filterinput" placeholder="Filter JSON" value=""></div></div><div class="panelContent" id="json-scrolling-panel" tabindex="0">

  |  
-- | --
/ | […]
"GET" |
/<path:path> | This route will direct to the public directory in our\n    react builds in the production environment for favicon\n    or index.html requests 
"GET" |
/api/auth/ | Authenticates a user.
"POST" |
/api/auth/login | Logs a user in.
"GET" |
/api/auth/logout | Logs a user out.
"POST" |
/api/auth/signup | Creates a new user and logs them in.
"GET" |
/api/auth/unauthorized | Returns unauthorized JSON when flask-login authentication fails.
"GET" |
/api/avatar/  | Querry the avatar information for rendering.
"PUT" |
/api/avatar/update | Updates the current avatar for logged in user.
"GET" |
/api/dailies/ | Query all dailies and return them in a list of dictionaries ordered by display order.
"DELETE" |
/api/dailies/ | Deletes selected Daily for current user.
"POST" |
/api/dailies/add | Add a Daily to Dailies list of current user.
"PUT" |
/api/dailies/edit | Edit selected Daily for current user.
"GET" |
/api/dailies/test | Route returns user with all associated routines.
"GET" |
/api/docs | Returns all API routes and their doc strings.
"GET" |
/api/habits/ | query all habits and return them in a list of dictionaries ordered by display order.
"DELETE" |
/api/habits/<id> | Deletes selected Habit from current user.
"POST" |
/api/habits/add | Add a new Habit to current user.
"PUT" |
/api/habits/edit | Edit selected Habit for current user.
"GET" |
/api/todos/ | query all todos and return them in a list of dictionaries ordered by display order.
"POST" |
/api/todos/add | add a todo and return them in a list of dictionaries. 
"GET" |
/api/users/ | Query for all users and returns them in a list of user dictionaries.
"GET" |
/api/users/<int:id> | Query for a user by id and returns that user in a dictionary.

</div></div></div></div></body></html>
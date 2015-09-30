* '''Type:''' loginState
* '''Description:''' Gets the login state of the current user. Returns the user info if the user is logged in.
* '''Authentication level:''' logged-in
* '''Parameters:''' none
* '''Response success:''' <code>true</code> if the user is logged in, <code>false</code> otherwise
* '''Response model:''': same as in [[API_login|login]].
* '''Example''': 
<code>
{
 "type": "loginState",
 "content" : {}
}
</code>

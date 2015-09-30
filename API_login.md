* '''Type:''' login
* '''Description:''' Logs in a user that is registered as PeopleViews user. Not used for SSO (OAuth).
* '''Parameters:'''
{|
! Name 
! Type 
! Values 
! Description 
! Optional 
|-
| user
| String
| username (or email address)
| The user's username or email address.
| no 
|-
| password
| String
| password
| The user's password in plaintext
| no
|-
|}
* '''Example''': 
<code>
{
 "type": "login",
 "content" : {
   "user": "test",
   "password": "tester"
 }
}
</code>

## +setup <option> <value>

This command is used to change or setup different settings for your server.

<br>

## Permissions
* Administrator

<br>

## Arguments (Option -> Value)


### Default Message Channel
To setup the default notification channel for the bot.<br>
`+setup message #staff-talk`
```
* message
   * #Channel Mention
```
<br><br>



### max. Account Bans
This will set the limit of bans a account is allowed to have based on the [statistics](#)<br>
`+setup maxBan 10`
```
* maxBan
   * Numeric (1,2,3,...)
```
<br><br>


### max. Account Kicks
This will set the limit of kicks a account is allowed to have based on the [statistics](#)<br>
`+setup maxKick 10`
```
* maxKick
   * Numeric (1,2,3,...)
```
<br><br>



### max. Account Reports
This will set the limit of reports a account is allowed to have based on the [statistics](#)<br>
`+setup maxReport 10`
```
* maxReport
   * Numeric (1,2,3,...)
```
<br><br>




### max. Account Reports
Using the following command you can enable auto ban users who exceed in either the ban, kick or report count.<br>
`+setup banOnExceed 1`
```
* banOnExceed
   * <0|1> (0 = off, 1 = on)
```
<br><br>




## Examples
```
 +setup #Channel
 +setup 12345678
```
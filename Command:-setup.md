## +setup <option> <value>

This command is used to change or setup different settings for your server.

<br>

## Permissions
* Administrator

<br>

## Arguments (Option -> Value)


### Default Message Channel
To setup the default notification channel for the bot.<br>
`+setup notificationChannelId #staff-talk`
```
* notificationChannelId
   * #Channel Mention
   * Channel ID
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




### Automatically ban Accounts who exceed statistic counter
Using the following command you can enable auto ban users who exceed in either the ban, kick or report count.<br>
`+setup banOnExceed 1`
```
* banOnExceed
   * <0|1> (0 = off, 1 = on)
```
<br><br>


### Automatically timeout Accounts who exceed statistic counter
Using the following command you can enable auto timeout users who exceed in either the ban, kick or report count.<br>
`+setup timeoutOnExceed 1`
```
* timeoutOnExceed 
   * <0|1> (0 = off, 1 = on)
```
<br><br>

### Set role to bypass statistic counter
Using the following command you can set a role which the statistic counter will ignore<br>
`+setup bypassRole 123456789`
```
* bypassRole 
   * RoleID
   * @Role (only works in discord)
```
<br><br>



### Min. Account Age
The following command lets you setup the minimum account age of a user <u>in days</u><br>
`+setup minAccAge 10`
```
* minAccAge
   * Numeric (1,2,3,4...) [days]
```
<br><br>




### Auto Ban Young Accounts
Lets you enable the automatic ban of accounts that are younger than the specified limit used with `minAccAge`</u><br>
`+setup banOnMinAccAge 0`
```
* banOnMinAccAge
   * <0|1> (0 = off, 1 = on)
```
<br><br>





### Auto Mute Young Accounts
If banning young accounts is something you dont want to enable, you can enable a auto timeout so you can investigate the account yourself and then decide to either ban the user or not</u><br>
`+setup timeoutOnMinAccAge 1`
```
* timeoutOnMinAccAge 
   * <0|1> (0 = off, 1 = on)
```
<br><br>


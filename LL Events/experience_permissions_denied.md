# [Event](events): experience_permissions_denied( [[key]] agent_id, [[integer]] reason ){ ; }
Triggered when the agent specified by agent_id denies experience permissions, or when permission is blocked for other reasons (specified by the error code reason).

* [[key]] **agent_id** – UUID of the avatar who denied or was blocked from granting permissions.
* [[integer]] **reason** – XP_ERROR_* error constant describing why permissions were denied.

## Examples
### Example 1
```LSL
// Simple experience watcher
string denied_region = "";
string experience_name = "";

default{
    state_entry(){
        llRequestExperiencePermissions(llGetOwner(), "");
        experience_name = llList2String(llGetExperienceDetails(NULL_KEY), 0);
    }

    experience_permissions(key agent){
        denied_region="";
        llOwnerSay("in "+ experience_name);
    }
    
    experience_permissions_denied(key agent, integer reason){
        denied_region = llGetRegionName( );
        llOwnerSay("out "+ experience_name);
        
    }
    
    changed(integer what){
        if(denied_region != "" && denied_region != llGetRegionName()){
           llRequestExperiencePermissions(llGetOwner(), "");
        }
    } 
}
```

## See Also
### Functions
* [[llRequestExperiencePermissions]]
* [[llGetExperienceErrorMessage]]
### Events
[experience permissions](https://wiki.secondlife.com/wiki/experience_permissions)

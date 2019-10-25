we want to have an intelligent wizard that helps configure the login system.

The wizard can be started at any time the system is running by querying `run_expert_system`.
Then a new URL is available `/login/configure`.

The configuration page has a left sidebar with a list of decisions to make. The center area is reserved for
the currently active item. The right sidebar is split vertically - above is a list of tasks that need done,
and below is a list of security issues to deal with.

![Layout diagram](https://github.com/Anniepoo/identity/blob/master/docs/wizardlayout.svg)

The user 

A design principle is that we only advise. We never block the user from continuing if they ignore our advice.
This means sometimes we need to let the user check something as complete.

Similarly, we never directly edit code, but we offer to change it.

It would be nice if the user could click 'skip this for now'. Though having 'next' always be enabled is a better UX solution.

We really just need a list of things that must be true, a list of goals, some that share variables,
and we start at the front and call each. If it fails, we call make_true(Goal), and that interacts with the user
to make the thing true.

But the list of goals could change (eg if you allow pw reset you must setup the backend email server),
so maybe it's more like an adventure game, where you must walk through the map, and it presents choices
and has planner like actions. Then automatically take the action when only one is possible.

Alternatively, we could have 2 phases - first we ask the user what they want to do, and then we 
copile what they need to do, and guide them through doing it. And maybe they can save their work
in the second part. 

## The Security Area

Should this be split into a true security area, and an area for things that may affect usability?


## Pages

### Help with Advisor

### Server setup
 * Will you need sessions for non-logged-in users?
 * Session length

### (Sec) Remove database reset

### 2FA

 * Check that 2FA methods can be recovered if the user does not have the device



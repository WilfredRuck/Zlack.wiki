## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar` - will be a sidebar
    + (main component goes here)

The following routes, defined in `App`, besides login & signup, will render components to the right of `NavBar`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/channels`
  + `ChannelIndex`
    + `ChannelIndexItem`
+ `/channel/:id`
  + `ChannelComponent`
  + `ChannelMessagesIndex`
    + `ChannelMessagesIndexItem`
+ `/channels/new`
  + `ChannelForm`
+ `/channels/edit`
  + `ChannelForm`
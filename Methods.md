## Public Methods
`public ZeroTierStatus GetStatus()`:

Returns a ZeroTierStatus object, which can report things such as whether the system is online, what the hexadecimal address of the client is, or what version of ZeroTier is running.

`public List<ZeroTierNetwork> GetNetworks()`:

Returns a list of all networks the system is connected to.

`public void JoinNetwork(string networkID, bool allowManaged = true, bool allowGlobal = false, bool allowDefault = false)`:

Tells the service to join a network, when passed a network ID, and allows you to set whether it has a Managed IP, a Global IP or is the Default Route.

`public void LeaveNetwork(string networkID)`:

Leaves the network specified.
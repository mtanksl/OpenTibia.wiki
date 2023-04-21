# Introduction

A lot happens when an `Incoming Packet` (green) arrives at the server.

Commands may call other `Commands` (yellow) using `Context.Current.AddCommand` method.

Commands may send `Outgoing Packets` (red) using `Context.Current.AddPacket` method.

Commands may generate `Events` (blue) using `Context.Current.AddEvent` method.

# Login example

[[/login.png|Login]]

# Logout example

[[/logout.png|Logout]]
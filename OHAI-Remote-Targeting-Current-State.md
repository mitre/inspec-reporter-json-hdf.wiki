# Notes from conversation with @cwolf on the topic

[aaronlippold](https://app.slack.com/team/U2VG3JMT2)  [09:17](https://chefcommunity.slack.com/archives/D8610D93L/p1647008234212729)
How goes the day?
[09:18](https://chefcommunity.slack.com/archives/D8610D93L/p1647008283140909)
So given we can’t add flags yet in an input, once I hit the lifecycle of the reporter plug-in, is the train connection still active to the endpoint or has that been closed already? I couldn’t find it in the developer docs or if it did exist how to reference it or use it

[cwolfe](https://app.slack.com/team/U7C4N32EQ)  [09:30](https://chefcommunity.slack.com/archives/D8610D93L/p1647009002982399)
inspec.backend.backend
[09:30](https://chefcommunity.slack.com/archives/D8610D93L/p1647009009139429)
it should still be active
[09:30](https://chefcommunity.slack.com/archives/D8610D93L/p1647009043101539)
Hrm, though that may only be available in the rsource DSL

[aaronlippold](https://app.slack.com/team/U2VG3JMT2)  [09:31](https://chefcommunity.slack.com/archives/D8610D93L/p1647009069830729)
Ok. And that should use the standard chef config, so i should be able to lift the code from chef client to establish the connection to ohai?
[09:31](https://chefcommunity.slack.com/archives/D8610D93L/p1647009083111379)
Yes, when I pry'd in it didn't seem to be avalible
[09:32](https://chefcommunity.slack.com/archives/D8610D93L/p1647009128729519)
backend did not seem to be there
[09:32](https://chefcommunity.slack.com/archives/D8610D93L/p1647009169755259)
I am using this as a reference - https://github.com/chef/chef/blob/7558c414030d082194d0d2b5f74279ce151517e9/lib/chef/client.rb#L574-L609 (edited) 
[09:33](https://chefcommunity.slack.com/archives/D8610D93L/p1647009217892329)
I know I may have to mess a bit with the connection to setup the connection
[09:34](https://chefcommunity.slack.com/archives/D8610D93L/p1647009296429729)
Do you think this make more sense as a core plugin?

[aaronlippold](https://app.slack.com/team/U2VG3JMT2)  [09:43](https://chefcommunity.slack.com/archives/D8610D93L/p1647009785268869)
I can try to pry in again at the reporter phase and see if backend is there
[09:43](https://chefcommunity.slack.com/archives/D8610D93L/p1647009815743269)
What's the trick to bundle exec ... with my plugin so I don't have to rebuild and reinstall it to test?
[09:43](https://chefcommunity.slack.com/archives/D8610D93L/p1647009823020749)
Like I would with inspec core

[cwolfe](https://app.slack.com/team/U7C4N32EQ)  [09:44](https://chefcommunity.slack.com/archives/D8610D93L/p1647009853599899)
Sorry, I'm in a meeting right now - I can answer in detail in a little while

[aaronlippold](https://app.slack.com/team/U2VG3JMT2)  [09:44](https://chefcommunity.slack.com/archives/D8610D93L/p1647009864469189)
Ok. Thank you. Have a good meeting
[09:44](https://chefcommunity.slack.com/archives/D8610D93L/p1647009878493189)
Hope the kids are doing well and talk to you soon

[cwolfe](https://app.slack.com/team/U7C4N32EQ)  [10:19](https://chefcommunity.slack.com/archives/D8610D93L/p1647011957293499)
I'm free now
[10:19](https://chefcommunity.slack.com/archives/D8610D93L/p1647011981185249)
To ease plugin development, install your plugin using path
[10:20](https://chefcommunity.slack.com/archives/D8610D93L/p1647012020953549)
bundle exec plugin install ../path/to/inspec-myplugin/lib/inspec-myplugin.rb

[aaronlippold](https://app.slack.com/team/U2VG3JMT2)  [10:20](https://chefcommunity.slack.com/archives/D8610D93L/p1647012046602949)
ahh I see --- cool
[10:21](https://chefcommunity.slack.com/archives/D8610D93L/p1647012060917219)
https://github.com/mitre/inspec-reporter-json-hdf/pull/21
[10:21](https://chefcommunity.slack.com/archives/D8610D93L/p1647012065136329)
is what I am working on
[10:21](https://chefcommunity.slack.com/archives/D8610D93L/p1647012078887299)
So the backend,,, is it only in the Resources DSL

[cwolfe](https://app.slack.com/team/U7C4N32EQ)  [10:22](https://chefcommunity.slack.com/archives/D8610D93L/p1647012132249379)
it is certainly there, but may be accessible otherwise
[10:22](https://chefcommunity.slack.com/archives/D8610D93L/p1647012137895449)
looking

[aaronlippold](https://app.slack.com/team/U2VG3JMT2)  [10:23](https://chefcommunity.slack.com/archives/D8610D93L/p1647012219244569)
I almost feel like this is a two part solution:
a core cli plugin that collects the data and adds to run_data
update of reporter plugins to use the new data
This was our original thought if I recall, the only reason we would need to add flags to Thor would be to --disable-ohai and --ohai-plugins=<list> which would override the default filter in (1)
[10:24](https://chefcommunity.slack.com/archives/D8610D93L/p1647012279394529)
And if you have a preference in how you would want run_data updated and where in the structure - please let me know
[10:26](https://chefcommunity.slack.com/archives/D8610D93L/p1647012401107409)
If you like, I can see if I can get this working in my PR above by layering this into the reporter plugin, then I can refactor to make it a core plugin in main and submit a PR. Just let me know what you think makes the most sense
[10:27](https://chefcommunity.slack.com/archives/D8610D93L/p1647012458417629)
When is 5x coming out by the way ... are you saving it for ChefConf again?

[cwolfe](https://app.slack.com/team/U7C4N32EQ)  [10:29](https://chefcommunity.slack.com/archives/D8610D93L/p1647012546212159)
No, it's scheduled to be a surprise. But soon.

[aaronlippold](https://app.slack.com/team/U2VG3JMT2)  [10:29](https://chefcommunity.slack.com/archives/D8610D93L/p1647012585114289)
LOL -- ok then -- we wait with baited anticipation

[cwolfe](https://app.slack.com/team/U7C4N32EQ)  [10:30](https://chefcommunity.slack.com/archives/D8610D93L/p1647012658200239)
I found where the resource gets its backend hook, I don't think that can be used - https://github.com/inspec/inspec/blob/a658bac10d4e8bf4401e214a215d4b08e7d42305/lib/inspec/resource.rb#L239

[aaronlippold](https://app.slack.com/team/U2VG3JMT2)  [10:31](https://chefcommunity.slack.com/archives/D8610D93L/p1647012717537819)
Can't be used in a reporter plugin you mean

[cwolfe](https://app.slack.com/team/U7C4N32EQ)  [10:32](https://chefcommunity.slack.com/archives/D8610D93L/p1647012730899209)
Right, not reachable from there

[aaronlippold](https://app.slack.com/team/U2VG3JMT2)  [10:32](https://chefcommunity.slack.com/archives/D8610D93L/p1647012748110849)
makes sense actually I expected that - if I could it would be a hack

[cwolfe](https://app.slack.com/team/U7C4N32EQ)  [10:32](https://chefcommunity.slack.com/archives/D8610D93L/p1647012749591689)
Might be able to reach another reference to backend another way

[aaronlippold](https://app.slack.com/team/U2VG3JMT2)  [10:33](https://chefcommunity.slack.com/archives/D8610D93L/p1647012788517989)
Any idea on what that could be?
[10:37](https://chefcommunity.slack.com/archives/D8610D93L/p1647013071928159)
If I am thinking about this correctly - and correct me - what we are really doing here is either a cli-plugin that is adding adding a mixin to the transport data object to collect init data and then just passing that to run_data right before we build out the control data. Could the collection part be a train plugin that is just a couple of mixin's that amends this data? (edited) 

[cwolfe](https://app.slack.com/team/U7C4N32EQ)  [10:39](https://chefcommunity.slack.com/archives/D8610D93L/p1647013156453099)
Not really. train plugins are loaded 1:1 with the transport. So if you choose -t ssh://, only the train-ssh transport is supposed to get loaded.
[10:40](https://chefcommunity.slack.com/archives/D8610D93L/p1647013212560189)
That may be broken.

[aaronlippold](https://app.slack.com/team/U2VG3JMT2)  [10:40](https://chefcommunity.slack.com/archives/D8610D93L/p1647013213992899)
Bummer, I was hoping I could just add a mixin to all transports to add the collection of data
[10:40](https://chefcommunity.slack.com/archives/D8610D93L/p1647013245042909)
Which is I think what folks would expect

[cwolfe](https://app.slack.com/team/U7C4N32EQ)  [10:41](https://chefcommunity.slack.com/archives/D8610D93L/p1647013272461239)
Likewise a reporter plugin is only loaded if it is used as output

[aaronlippold](https://app.slack.com/team/U2VG3JMT2)  [10:41](https://chefcommunity.slack.com/archives/D8610D93L/p1647013293091619)
What's is broken that only one transport plugin is loaded?
[10:41](https://chefcommunity.slack.com/archives/D8610D93L/p1647013307025629)
Yup, only load what you use, that makes sense

[cwolfe](https://app.slack.com/team/U7C4N32EQ)  [10:42](https://chefcommunity.slack.com/archives/D8610D93L/p1647013331943939)
No, I meant we may be loading all train plugins but only using the requested one, which I would consider broken
[10:42](https://chefcommunity.slack.com/archives/D8610D93L/p1647013346345009)
so don't rely on it , we might fix it
[10:43](https://chefcommunity.slack.com/archives/D8610D93L/p1647013421166919)
(I'm not sure about that)

[aaronlippold](https://app.slack.com/team/U2VG3JMT2)  [10:43](https://chefcommunity.slack.com/archives/D8610D93L/p1647013422812029)
So what do you think the best plan of attack is?
[10:43](https://chefcommunity.slack.com/archives/D8610D93L/p1647013434703399)
I can't do it in the reporter plugin
[10:44](https://chefcommunity.slack.com/archives/D8610D93L/p1647013458071609)
And it doesn't make sense to make a whole new transport (edited) 
[10:44](https://chefcommunity.slack.com/archives/D8610D93L/p1647013481522339)
as I want to collect on all transport
*
[cwolfe](https://app.slack.com/team/U7C4N32EQ)  [10:45](https://chefcommunity.slack.com/archives/D8610D93L/p1647013511146859)
No easy way forward that I see. Maybe make a new plugin type, CLI option, which isn't easy because CLI option handling is a huge mess now, and add it as a CLI option plugin.
[10:46](https://chefcommunity.slack.com/archives/D8610D93L/p1647013566637799)
Or drop the plugin idea and just do it as a CLI option directly, no plugin, and then use the data if available in your reporter.

[aaronlippold](https://app.slack.com/team/U2VG3JMT2)  [10:46](https://chefcommunity.slack.com/archives/D8610D93L/p1647013604527909)
So a direct PR to inspec-core is the only way at the moment

[cwolfe](https://app.slack.com/team/U7C4N32EQ)  [10:47](https://chefcommunity.slack.com/archives/D8610D93L/p1647013620965389)
one way or the other, as far as I see
*
[aaronlippold](https://app.slack.com/team/U2VG3JMT2)  [10:47](https://chefcommunity.slack.com/archives/D8610D93L/p1647013624286239)
I assume you guys would like this and support the idea

[cwolfe](https://app.slack.com/team/U7C4N32EQ)  [10:47](https://chefcommunity.slack.com/archives/D8610D93L/p1647013649863039)
I like it but I don't control the priorities, Lokesh does

[aaronlippold](https://app.slack.com/team/U2VG3JMT2)  [10:47](https://chefcommunity.slack.com/archives/D8610D93L/p1647013663104259)
From a business perspective this solves a huge gap. inventory which agencies have a big problem with (edited) 
[10:49](https://chefcommunity.slack.com/archives/D8610D93L/p1647013753774259)
OK. I think I can sell it, it is a requirement for DOD, Fed, etc and VMWare needs it for their integration of inspec into their products which is going well

[cwolfe](https://app.slack.com/team/U7C4N32EQ)  [10:49](https://chefcommunity.slack.com/archives/D8610D93L/p1647013777818529)
SOunds good

[aaronlippold](https://app.slack.com/team/U2VG3JMT2)  [10:50](https://chefcommunity.slack.com/archives/D8610D93L/p1647013818883589)
did we add --passthrough as a cli option yet
[10:50](https://chefcommunity.slack.com/archives/D8610D93L/p1647013837387079)
or is it still locked to inspec.config at the moment

[cwolfe](https://app.slack.com/team/U7C4N32EQ)  [10:52](https://chefcommunity.slack.com/archives/D8610D93L/p1647013928062529)
Does not appear to be a CLI option

[aaronlippold](https://app.slack.com/team/U2VG3JMT2)  [10:53](https://chefcommunity.slack.com/archives/D8610D93L/p1647013998986989)
How much time to I have to get these PRs in before the first release of 5.x

[cwolfe](https://app.slack.com/team/U7C4N32EQ)  [10:55](https://chefcommunity.slack.com/archives/D8610D93L/p1647014119504659)
I can't really answer that, but don't count on it

[aaronlippold](https://app.slack.com/team/U2VG3JMT2)  [10:55](https://chefcommunity.slack.com/archives/D8610D93L/p1647014127465639)
Ok. I will add that to the list as well -- would you want --passthrough on the cli replace the data in .config file or merge - I would think its a merge function
[10:55](https://chefcommunity.slack.com/archives/D8610D93L/p1647014139795989)
OK. So soon is what your say ... got it
[10:55](https://chefcommunity.slack.com/archives/D8610D93L/p1647014141361989)
lol
[10:55](https://chefcommunity.slack.com/archives/D8610D93L/p1647014143550149)
thanks

[cwolfe](https://app.slack.com/team/U7C4N32EQ)  [10:57](https://chefcommunity.slack.com/archives/D8610D93L/p1647014226422069)
The Config class handles all the merging - it does too much, probably. https://github.com/inspec/inspec/blob/a658bac10d4e8bf4401e214a215d4b08e7d42305/lib/inspec/config.rb#L437
[10:57](https://chefcommunity.slack.com/archives/D8610D93L/p1647014240558309)
You just need to define a CLI option.

[aaronlippold](https://app.slack.com/team/U2VG3JMT2)  [11:00](https://chefcommunity.slack.com/archives/D8610D93L/p1647014440326129)
Ok. I will have AJ start working on a direct PR for the ohai stuff, I will add passthrough to the todo list.
Also, you said if we were to add data elements to the core JSON reporter you want them as top-level elements so they are not breaking changes with the current tools.
What is on my list at the moment is:
target { basic ohai data about trarget + ec2 | docker | k8s | if ohai has it and we are on that kind of target }
add cli passthrough for run-time info - already a top level element
attestation - (sister to waiver but does pass|fail vs 'skip` ) - I would like to just borrow from the waiver code given they are almost the same thing just setting control status to the 'other states'
[11:00](https://chefcommunity.slack.com/archives/D8610D93L/p1647014447958639)
Thanks for the time today

[cwolfe](https://app.slack.com/team/U7C4N32EQ)  [11:01](https://chefcommunity.slack.com/archives/D8610D93L/p1647014474069459)
Glad to help

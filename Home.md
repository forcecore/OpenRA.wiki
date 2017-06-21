Some stuff for Engine Modders, what I got to know during modding

* Start from YAML modding. : https://github.com/OpenRA/OpenRA/wiki/Traits See traits first.
* If you need to make up stuff, start modding traits first. It is the easiest one.
* Get to know CPos, WPos : https://github.com/OpenRA/OpenRA/wiki/World-Coordinate-System
* Then to compute Cos, Sin, Tan, there's WAngle class.
* Almost everything is computed in int; float may be computed differently on different systems. (Does happen! If you run something on a server vs on a PC the computation result can be different. CPU and GPU compute float differently too)
* If you need to mod activities, read the comments in Activity.cs first. Then have a look at Activities/Transform.cs to see how to use ChildActivity. Many other activities use SequenceActivities which is not good examples. They will be refactored soon in OpenRA main repository.
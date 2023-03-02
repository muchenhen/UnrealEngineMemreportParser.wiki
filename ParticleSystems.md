## ParticleSystems

```
Size,Name,PSysSize,ModuleSize,ComponentSize,ComponentCount,CompResSize,CompTrueResSize
     17608,/Game/vfx/particles/test.test,376,17232,0,0,0,0
```

- `Size` : 该粒子占用的内存大小 [^1]
- `Name` : 该粒子的名称
- `PSysSize` : 该粒子的系统的大小，内存占用
- `ModuleSize` : 该粒子的模块的大小，内存占用， 可能是指定了多少中材质或者效果
- `ComponentSize` : 该粒子的组件的大小，内存占用，可能是指定了多少个组件来控制粒子行为
- `ComponentCount` : 该粒子的组件的数量，可能是指定了有多少个实例使用了这个粒子系统
- `CompResSize` : 该粒子的组件的资源大小，可能是指定了这些组件占用了多少内存或者显存
- `CompTrueResSize` : 该粒子的组件的真实资源大小，可能是指定了这些组件在运行时实际占用了多少内存或者显存



[^1]: [Blueprint Sets | Unreal Engine Documentation.](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/Blueprints/UserGuide/Sets/) Accessed 2023/2/28.
<!-- - FSortedParticleSet 是一个结构体，用于存储粒子系统的相关信息¹。
- const FString& InName 是一个字符串参数，表示粒子系统的名称⁸⁹。
- int32 InSize 是一个整数参数，表示粒子系统的大小（可能是内存占用或者渲染面积）¹。
- int32 InPSysSize 是一个整数参数，表示粒子系统的模板大小（可能是指定了多少种粒子类型）¹。
- int32 InModuleSize 是一个整数参数，表示粒子系统的模块大小（可能是指定了多少种材质或者效果）¹。
- int32 InComponentSize 是一个整数参数，表示粒子系统的组件大小（可能是指定了多少个组件来控制粒子行为）¹。
- int32 InComponentCount 是一个整数参数，表示粒子系统的组件数量（可能是指定了有多少个实例使用了这个粒子系统）¹。
- FResourceSizeEx InComponentResourceSize 是一个结构体参数，表示粒子系统的组件资源大小（可能是指定了这些组件占用了多少内存或者显存）²³。
- FResourceSizeEx InComponentTrueResourceSize 是一个结构体参数，表示粒子系统的组件真实资源大小（可能是指定了这些组件在运行时实际占用了多少内存或者显存）²³。

希望这些信息对您有所帮助。😊

Source: Conversation with Bing, 2023/2/28(1) Blueprint Sets | Unreal Engine Documentation. https://docs.unrealengine.com/4.26/en-US/ProgrammingAndScripting/Blueprints/UserGuide/Sets/ Accessed 2023/2/28.
(2) FString | Unreal Engine 4.27 Documentation. https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/ProgrammingWithCPP/UnrealArchitecture/StringHandling/FString/ Accessed 2023/2/28.
(3) FString | Unreal Engine Documentation. https://docs.unrealengine.com/4.26/en-US/API/Runtime/Core/Containers/FString/ Accessed 2023/2/28.
(4) Making Material Parameters | Unreal Engine Documentation. https://docs.unrealengine.com/4.26/en-US/RenderingAndGraphics/Materials/HowTo/Making_Parameters/ Accessed 2023/2/28.
(5) Property Specifiers | Unreal Engine Documentation. https://docs.unrealengine.com/4.26/en-US/ProgrammingAndScripting/GameplayArchitecture/Properties/Specifiers/ Accessed 2023/2/28.
(6) Unreal Engine Materials | Unreal Engine 5.1 Documentation. https://docs.unrealengine.com/en-US/Engine/Rendering/Materials/index.html Accessed 2023/2/28.
(7) FStrings and TArrays within Unreal | by Danny Padron | Medium. https://danny-padron09.medium.com/fstrings-and-tarrays-within-unreal-d52cd254c15f Accessed 2023/2/28.
(8) FString | Unreal Engine ドキュメント. https://docs.unrealengine.com/4.26/ja/ProgrammingAndScripting/ProgrammingWithCPP/UnrealArchitecture/StringHandling/FString/ Accessed 2023/2/28.
(9) FString | Unreal Engine Documentation. https://docs.unrealengine.com/en-US/API/Runtime/Core/Containers/FString/index.html Accessed 2023/2/28. -->
# Unreal C++ Sandbox

Unreal Engine 5 C++ gameplay code. It holds source files that you can drop into a UE5 project, not a full project you open on its own.

## What's here

### `UHealthComponent`
A reusable health component you can add to any actor, from C++ or Blueprints.

- Listens to the owner's `OnTakeAnyDamage`, so the usual `UGameplayStatics::ApplyDamage` works with no extra wiring.
- Clamps health between 0 and `MaxHealth`, and ignores damage and healing once the actor is dead.
- `OnHealthChanged` event (Blueprint-assignable) fires with the new health and the change amount, for health bars, hit effects or death logic.
- Blueprint functions: `Heal`, `GetHealth`, `GetMaxHealth`, `IsDead`.
- `MaxHealth` is editable per actor in the Details panel.
- Doesn't tick, so it costs nothing per frame.

Files: [`Source/Sandbox/HealthComponent.h`](Source/Sandbox/HealthComponent.h), [`Source/Sandbox/HealthComponent.cpp`](Source/Sandbox/HealthComponent.cpp)

## Using it in your project
1. Copy `HealthComponent.h` and `HealthComponent.cpp` into your project's `Source/<YourModule>/` folder.
2. Change `SANDBOX_API` in the header to your module's API macro (for example `MYGAME_API`).
3. Regenerate project files and build.
4. In the editor, select an actor and choose **Add Component → Health**.

## Tech
- Unreal Engine 5
- C++
- Git LFS set up for `.uasset` / `.umap` files

The ability system works using tags to identify if an ability is supposed to be called on something or not. If the affect tags match the tags on the entity, the effect (currently a void(void) function) is called. 

It's still quite small, but it works according to the following example:

```
UniqueID entity = AddEntity();
auto testLambda = []() { Log::Print("Test function ran, ability system works.");	};
myAbilitySystem.AddTag(AbilityTag::Player, entity);

Ability testAbility1(std::vector<AbilityTag>{AbilityTag::Player}, std::vector<AbilityTag>{}, testLambda, false);
Ability testAbility2(std::vector<AbilityTag>{AbilityTag::Player}, std::vector<AbilityTag>{AbilityTag::Player}, testLambda, false);
Ability testAbility3(std::vector<AbilityTag>{AbilityTag::Any}, std::vector<AbilityTag>{AbilityTag::Player}, testLambda, true);
Ability testAbility4(std::vector<AbilityTag>{AbilityTag::Any}, std::vector<AbilityTag>{AbilityTag::Player}, testLambda, false);

myAbilitySystem.StartAbilityOnEntity(testAbility1, entity);
myAbilitySystem.StartAbilityOnEntity(testAbility2, entity);
myAbilitySystem.StartAbilityOnEntity(testAbility3, entity);
myAbilitySystem.StartAbilityOnEntity(testAbility4, entity);

// This will output:
( ) Test function ran, ability system works.
( ) Test function ran, ability system works.

```
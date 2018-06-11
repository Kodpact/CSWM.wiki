Welcome to the CSWM wiki!

Creating Weapons is very easy, as you do not need to hook forwards using hamsandwich.


============================== **Creating Weapon** ==============================

This will create weapon & returns its index in weapons array.

`new Weapon = CreateWeapon("m82", Sniper, "Parker Hale M82");`

Function Parameters:
* Weapon Model Name
* Weapon Type
* Weapon Name

CSWM Module Does Nothing With Weapon Name, But You May Create Weapon Menu Using AMXX, So You Will Need Weapon Name.
Weapon Type Can Be Pistol (P228), ShotGun (XM1014), Rifle (AK47), Sniper (AWP).

============================== **Editing Weapon Parameters** ==============================

At First We Have To Create Weapon Deploy (Coz You Are Deploying Weapon Before Shooting From It :gun: )

`BuildWeaponDeploy(Weapon, 4, 1.0);`

Function Parameters:
* Weapon Index In Weapons Array
* Deploy Animation Index
* Deploy Animation Duration

You Will Need Half Life Model Viewer Coz You Don't Know Those Parameters.
First Open Your Weapons ViewModel
And Open Sequences Tab (Not Sure If Tab Is Called Such Name)
And Get Weapons Deploy Anim & Its Duration.

Next One Is Shooting Parameters

`BuildWeaponShoot(Weapon, { 1, 2, 1 }, 46.0 / 30, 0.1, 0.9, 0.7);`

Function Parameters:
* Weapon Index
* Shoot Animation (It's Array With Size of 3)
* Animation Duration (After This, Weapon Will Be Switched Into Idle Mode)
* Delay (Time Before Next Shot)
* Damage (Damage Multiplier For Weapon)
* Recoil (Recoil Multiplier For Weapon)

Damage & Recoil Multipliers Are Actually Multipliers Of Their Original Weapons. :gun: 

Reload Time! (No Ammo? :running_man:)

`BuildWeaponReload(Weapon, 3, 100.0 / 37);`

Function Parameters:
* Weapon Index
* Reload Animation
* Reload Time

I Think Here Everything Is Easy To Understand, So Lets Continue. :sheep:
Next, You Have To Set Weapons Attack Sound.

`BuildWeaponFireSound(Weapon, "weapons/m82-1.wav");`

Function Parameters:
* Weapon Index
* Sound Name

Make Sure Sound Name Is Into Following Directory cstrike/sound/* :ocean:

What Is A Weapon Without Ammunition? :dagger: 
So Lets Build Our Weapons Ammunition

`BuildWeaponAmmunition(Weapon, 10, WAmmoType_762Nato)`

Function Parameters:
* Weapon Index
* Weapon Clip Size
* Weapon Ammo Index

Weapon Ammo Index ? What is This ?
Well, Zombie Mods' Extra Items Are Using Its Original Weapons' Ammo Type, So That's Bad, But Using This Module You Can Set Your Own Ammo Type On Weapon, And You Can Create A New One Too! :+1: 
There's WAmmoType Enum For Original CS Ammoes.
I'll Write Wiki For That And For Some Others Later, You Can View Natives From CSWM Include File.

Other CSWM Natives:

`PrecacheWeaponModel(Name, ...)`
// Precaches Weappon Models (This Is Same As precache_model), Infinite Arguments

`PrecacheWeaponSound(Name, ...)`
// Precaches Weappon Sounds (This Is Same As precache_sound), Infinite Arguments

`PrecacheWeaponGeneric(Name, ...)`
// Precaches Weappon Generics (This Is Same As precache_generic), Infinite Arguments





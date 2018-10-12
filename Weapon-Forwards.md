Weapon Forwards are main things for creating custom weapons. There are few forwards that will help you to customize weapon on call:

- WForward_SpawnPost - After weapon is given to player.
- WForward_DeployPost - After player deploys a weapon.
- WForward_PrimaryAttackPre - Before primary attack is called, you can prevent it.
- WForward_PrimaryAttackPrePost - Primary Attack is called but Recoil, Animation (And possibly Attack2 parameters too) are  not set.
- WForward_PrimaryAttackPost - After primary attack is called.
- WForward_SecondaryAttackPre - Before secondary attack is called, you can prevent it.
- WForward_SecondaryAttackPost - After secondary attack is called.
- WForward_ReloadPre - Before player tries to reload, you can prevent it.
- WForward_ReloadPost - After reload is called, not after player has reloaded, but when started.
- WForward_HolsterPost - After player retires a weapon. (Deploys another or drops current one)
- WForward_DropPost - After player drops weapon (*At the moment when weapon is dropped in the world).
- WForward_DamagePre - Before weapon damages someone.
- WForward_DamagePost - After weapon damages someone.


Following code creates weapon and hooks primary attack pre forward (Function should have only 1 parameter - weapon entity index):

     new Weapon = CreateWeapon("oicw", Rifle, "OICW");
     RegisterWeaponForward(Weapon, WForward_PrimaryAttackPre, "OICW_PrimaryAttackPre");


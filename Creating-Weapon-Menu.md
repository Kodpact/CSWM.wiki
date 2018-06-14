If you are going to create your own menu for your weapons, then this code may help you.

        #include <amxmodx>
        #include <amxmisc>
        #include <cswm>

        new WeaponsMenu;

        public plugin_init()
        {
                register_plugin("Weapons Menu", "1.45 Beta", "Ghost");
                WeaponsMenu = menu_create("Weapons Menu:\n", "Handler_WeaponsMenu");
                register_clcmd("say /wmenu", "ClCmd_WeaponsMenu");
        }

        public plugin_cfg()
        {
	        new WeaponName[32];
	        for (new Index = 0; Index < GetWeaponCount(); Index++)
	        {
		        GetWeaponName(Index, WeaponName, charsmax(WeaponName));
		        menu_additem(WeaponsMenu, WeaponName);
	        }
        }

        public ClCmd_WeaponsMenu(PlayerID)
        {
                if (!is_user_alive(PlayerID))
                        return;
        
                menu_display(PlayerID, WeaponsMenu);
        }

        public Handler_WeaponsMenu(PlayerID, MenuID, ItemID)
        {
                if (ItemID < 0 || !is_user_alive(PlayerID))
                        return;
        
                new WeaponName[32];
                GetWeaponName(ItemID, WeaponName, charsmax(WeaponName));
                #if AMXX_VERSION_NUM == 183
                client_print_color(PlayerID, 0, "You Have Bought:^03 %s^01.", WeaponName);
                #else
                client_print(PlayerID, print_chat, "You Have Bought: %s.", WeaponName);
                #endif
                GiveWeaponByID(PlayerID, ItemID);
        }

To fix code format in AMXX Studio, use Tools > Indenter.
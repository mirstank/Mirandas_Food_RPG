# mirandas_food_RPG
This is a text-based RPG game that allows you to type directions: "north","south","west","east" to go around to different food shops to buy foods which give you powerups that are listed in the description of them. Go to your inventory and eat those foods to boost your stats, and go back to the boss room to fight and defeat the boss.

# libraries used
    import os
    import random

# starting screen
    def intro():
        print("\tHello player, welcome to your mukbang adventure please make sure to read everything down below:)\n\n"
              "Make money and buy treats with your $100 starting currency.\n"
              "fight big chungus to earn more, and use food for power-ups. To access foods go to your inventory. The more food you eat, the more damage/powerups you get\n"
              "careful tho because if you go bankrupt, get beaten to the pulp, or eat too much, you will lose :(\n\n"
              "type in quit to quit :(\n"
              "moves: type 'north', 'south', 'east', or 'west' to go around to different food shops, discover new places and maybe they will have foods u want??\n"
              "you're currently in the boss room, fight right now(not reccomended) or type in different directions to buy foods and come back to do more dmg on the boss. good luck!\n")
        input("Press ENTER to continue...")

# clear the screen
    def clear():
        os.system('cls' if os.name == 'nt' else 'clear') 
    
    def pause():
        input("\n(press ENTER) ")


# rooms and food items in a nested dic
    room = { # my lists for diff rooms
        'boss room': {'north': 'hotpot','south': 'cheesecake store',
            'boss' : 'big chungus'},
        #hotpot
        'hotpot': {'south': 'boss room',
            'items': ['spicy hotpot', 'beef hotpot', 'veg hotpot', 'reg hotpot', 'mystery liquid??']},
        'cheesecake store': {'north': 'boss room','south': 'pizzeria','east' : 'burger town',
            'items': ['strawberry cheesecake', 'plain cheesecake', 'mystery cheesecake']},
        'pizzeria' : {'north': 'cheesecake store',
            'items': ['pepperoni pizza', 'cheese pizza', 'mystery dough']},
        'burger town' : {'west': 'cheesecake store','north' : 'tanhulu stand', 'east' : "mac and cheese",
            'items': ['cheeseburger', 'veggie burger', 'hamburger', 'mystery BORGOR??']},
        'tanhulu stand' : {'south' : 'burger town',
            'items': ['strawberry tanhulu', 'grape tanhulu', 'mixed tanghulu', 'mystery tung tung sahur??']},
        'mac and cheese' : {'west' : 'burger town','south' : 'budak ramen',
            'items': ['mirandas mac', 'mystery cheese??']},
        'budak ramen' : {'north' : 'mac and cheese','south' : 'secret boba shop',
            'items': ['carbonara ramen', '2x spicy ramen', 'spicy ramen', 'SPICY INSTA KILL??']},
        'secret boba shop' : {'north' : 'budak ramen',
            'items': ['classic milk tea', 'taro milk tea', 'disgusting teaspoon shop boba (death!?!?)']}
       
    }
    
    FOODS = {
        #hot pot
        'spicy hotpot': {"price" : 45, "hunger": 12, "effect" : "attack bonus"},'beef hotpot': {"price" : 32, "hunger": 5, "effect" : "heal"},'veg hotpot': {"price" : 16, "hunger": 16, "effect" : "heal"},'reg hotpot': {"price" : 30, "hunger": 24, "effect" : None},'mystery liquid??': {"price" : 60, "hunger": 33, "effect" : random.choice(["attack bonus", "heal"])},
    
        #cheesecake store
        'strawberry cheesecake': {"price" : 11, "hunger": 11, "effect" : "defense bonus"},'plain cheesecake': {"price" : 9, "hunger": 8, "effect" : "heal"},'mystery cheesecake': {"price" : 40, "hunger": 21, "effect" : random.choice(["defense bonus", "heal"])},
    
        #pizzeria
        'pepperoni pizza': {"price" : 21, "hunger": 6, "effect" : "attack bonus"},'cheese pizza': {"price" : 18, "hunger": 9, "effect" : "heal"},'mystery dough': {"price" : 50, "hunger": 5, "effect" : random.choice(["attack bonus", "heal"])},
    
        #burger town
    
        'cheeseburger': {"price" : 8, "hunger": 5, "effect" : "heal"},'veggie burger': {"price" : 11, "hunger": 6, "effect" : "heal"},'hamburger': {"price" : 10, "hunger": 19, "effect" : "defense bonus"},'mystery BORGOR??': {"price" : 67, "hunger": 67, "effect" : random.choice(["heal", "defense bonus", "attack bonus"])},
        #tanhulu stand
        'strawberry tanhulu': {"price" : 3, "hunger": -10, "effect" : "heal"},'grape tanhulu': {"price" : 6, "hunger": -12, "effect" : "heal"},'mixed tanghulu': {"price" : 7, "hunger": -15, "effect" : "heal"},'mystery tung tung sahur??': {"price" : 40, "hunger": -5, "effect" : random.choice(["heal", "defense bonus", "attack bonus"])},
    
        #mac and cheese
        'mirandas mac': {"price" : 15, "hunger": 7, "effect" : "attack bonus"},'mystery cheese??': {"price" : 50, "hunger": 8, "effect" : random.choice(["heal", "attack bonus"])},
    
        #budak ramen
        'carbonara ramen': {"price" : 25, "hunger": 20, "effect" : "heal"},'2x spicy ramen': {"price" : 30, "hunger": 22, "effect" : "attack bonus"},'spicy ramen': {"price" : 20, "hunger": 24, "effect" : "attack bonus"},'SPICY INSTA KILL??': {"price" : 1000, "hunger": None, "effect" : "insta kill -50,000 dmg"},
        #secret boba shop
        'classic milk tea': {"price" : 5, "hunger": -17, "effect" : "heal"},'taro milk tea': {"price" : 7, "hunger": -14, "effect" : "heal"},'disgusting teaspoon shop boba (death!?!?)': {"price" : 100, "hunger": None, "effect" : "instant game over"},
    }
  
    inventory = [] #empty list, appendable 
    current_room = 'boss room'
    msg = ''
    running = True # so u can control when they end

# data
    START_MONEY = 100
    PLAYER_HP = 1000
    BOSS_HP = 2000
    BOSS_NAME = "BIG CHUNGUS"

# data for hunger bar & powerups

    HUNGER_MAX = 100
    HUNGER_LOW_THRESHOLD = 20
    HUNGER_FIGHT_PLUS = 2
    HUNGER_FIGHT_MINUS = 4
    BASE_DMG = 50
    LOW_DMG = 15
    POWER_BONUS_PER_ITEM = 100
    HEAL_AMOUNT = 250
    SHIELD_TURNS = 2
    DEFENSE_AMOUNT_PER_ITEM = 30
    DEFENSE_TURNS_PER_ITEM = 3
    BOSS_HIT = 100
    CASH_PER_50 = 10
    
# game state, appendable
    game_state = {
        "current_room": "boss room",
        "inventory": [],
        "money": 100,
        "hp": 1000,
        "boss_hp": 1000,
        "hunger": 0,
        "shield_turns": 0,
        "power_bonus_next": 0,
        "instakill_next": False,
        "defense_amount": 0,
        "defense_turns": 0,
        "msg": "",
        "running": True,
    }

# using the random library to get random effects
    RANDOM_EFFECT = {
        None: None,
        "heal": "heal",
        "attack bonus": "power",
        "defense bonus": "defense",
        "insta kill -1,000 dmg": "instakill",
        "instant game over": "death",}


# stats
    def hud(gs):
        print(f"u are in the {gs['current_room']}")
        print(f"HP: {gs['hp']}/1000   Boss: {gs['boss_hp']}/1000   Hunger: {gs['hunger']}/100   $: {gs['money']}")
        shield_power = (f"Shield: {gs['shield_turns']} hit(s)" if gs["shield_turns"] > 0 else "Shield: none")
        def_power = f"Defense: -{gs['defense_amount']} dmg for {gs['defense_turns']} boss hit(s)" if gs["defense_turns"] > 0 else "Defense: none"
        pow_hit = f"Power next hit: +{gs['power_bonus_next']}" if gs["power_bonus_next"] else "Power next hit: 0"
        print(f"{shield_power} , {def_power}")
        print(f"{pow_hit} , Instakill next hit: {bool(gs['instakill_next'])}")
        print(f"Inventory: {gs['inventory'] if gs['inventory'] else 'nothing'}")
        print("-" * 42)
# lose
    def lose(gs, reason):
        print(f"\n{reason} sorry better luck next time!!!")
        gs["running"] = False

# reason for loss
    def check_lose(gs):
        if gs["hunger"] > HUNGER_MAX:
            lose(gs, "you over ate !!")
            return True
        if gs["hp"] <= 0:
            lose(gs, "big chungus got to u..")
            return True
        return False
# present place
    def move(gs, direction):
        here = room.get(gs["current_room"], {})
        if direction in here:
            place = here[direction]
            gs["current_room"] = place
            gs["msg"] = f"welcome to {place}."
        else:
            gs["msg"] = "dead end sry :( pls type the other directions"

# list of shops
    def list_shop(gs):
        items = room.get(gs["current_room"], {}).get("items", [])
        if not items:
            print("none to see heree!!") #shouldnt happen cus there is a shop for every destination
            return []
        print("here are all the options of food!")
        for i, it in enumerate(items, 1):
            info = FOODS.get(it, {"price":"?", "hunger":"?", "effect":None})
            article = "an" if it[0].lower() in 'aeiou' else "a"
            print(f" {i:>2}. {article} {it}  , ${info['price']} , hunger +{info['hunger']} , effect: {info['effect']}")
        return items

# how to buy from the shops, + buying to append to game state and inv
    def handle_shop(gs):
        items = list_shop(gs)
        if not items:
            return
        print("\n(PLEASE READ!!! type: 'buy <the number of which food you want>', or 'back' to leave after you buy something)")
        while True:
            cmd = input("> ").strip().lower()
            if cmd == "back":
                return
           
            #len is for return and the idx is for iterating over a sequence
            if cmd.startswith("buy" or "Buy"):
                parts = cmd.split() #this breaks the string donw
                if len(parts) != 2 or not parts[1].isdigit():
                    print("format: buy <number>")
                    continue
                index_value = int(parts[1]) - 1
                if not (0 <= index_value < len(items)):
                    print("invalid pls try again")
                    continue
                item = items[index_value]
                info = FOODS.get(item)
                if not info:
                    print("invalid")
                    continue
                if gs["money"] < info["price"]:
                    print("too broke sry")
                    continue
                gs["money"] -= info["price"]
                gs["inventory"].append(item)
                print(f"bought {item} for ${info['price']} (balance ${gs['money']})")
            else:
                print("buy 'the number label' or 'back'")

# applying powerups
  def apply_powerups(gs, name):
      info = FOODS.get(name, {"price":0, "hunger":0, "effect":None})
      ran_eff = info.get("effect")
      if isinstance(ran_eff, (list, tuple)):
          rolled = random.choice(ran_eff)
          print(f"(mystery rolled: {rolled})")
          ran_eff = rolled
      elif "mystery" in name.lower():
          print(f"(mystery rolled: {ran_eff})")
  
      eff = RANDOM_EFFECT.get(ran_eff, None)
      h = info.get("hunger")
      if h is None:
          h = 0
      gs["hunger"] += h
      if eff == "heal":
          healed = min(HEAL_AMOUNT, 1000 - gs["hp"])
          gs["hp"] += healed
          print(f"you eat {name} and heal {healed} HP")
          return False
      elif eff == "power":
          gs["power_bonus_next"] += POWER_BONUS_PER_ITEM
          print(f"you eat {name}.yummmm! your power stack: (+{POWER_BONUS_PER_ITEM}, now u have +{gs['power_bonus_next']})")
          return True
      elif eff == "shield":
          gs["shield_turns"] += SHIELD_TURNS
          print(f"you eat {name}. now u have +{SHIELD_TURNS} ( in total {gs['shield_turns']}).")
          return False
      elif eff == "instakill":
          gs["instakill_next"] = True
          print(f"you DEVORE {name}. a huge wave shakes big chungus")
          return True
      elif eff == "defense":
          gs["defense_amount"] += DEFENSE_AMOUNT_PER_ITEM
          gs["defense_turns"] += DEFENSE_TURNS_PER_ITEM
          print(f"you eat {name}. your defense is up -{DEFENSE_AMOUNT_PER_ITEM} dmg for {DEFENSE_TURNS_PER_ITEM} boss hit(s)")
          print(f"(total defense now -{gs['defense_amount']} for {gs['defense_turns']} hits)")
          return False
      elif eff == "death":
          lose(gs, "that cursed drink ended you instantly lol get better…")
          return False
      else:
          print(f"you eat {name}. yumm (+{h} hunger)")
          return False

# inv mechanics
    def use_inventory(gs):
        if not gs["inventory"]:
            print("your inventory is empty, lets go fill it up! type 'back':")
        else:
            print("Inventory (type item names, pls make sure it is comma-separated if u are eating multiple items to eat or 'back' to exit):")
        for it in sorted(set(gs["inventory"])):
            print(" -", it)
        while True:
            line = input("> ").strip() #input and encaptures string for user to enter
            if line.lower() == "back":
                return
            picks = [p.strip() for p in line.split(",") if p.strip()]
            if not picks:
                print("enter item name(s) or 'back'")
                continue
            for p in picks:
                match = None
                for it in gs["inventory"]:
                    if it.lower() == p.lower():
                        match = it
                        break
                if not match:
                    print(f"you don't have: {p}")
                    continue
                gs["inventory"].remove(match)
                apply_powerups(gs, match)
                if check_lose(gs):
                    return
            print(f"(HP {gs['hp']} , Hunger {gs['hunger']} , Shield {gs['shield_turns']} , Defense -{gs['defense_amount']} x{gs['defense_turns']} amount of turns)")

# money award
    def award_cash(gs, dmg, offensive_used_this_hit):
        if offensive_used_this_hit or dmg <= 0:
            return
        chunks = dmg // 50
        if chunks > 0:
            gain = chunks * CASH_PER_50
            gs["money"] += gain
            print(f"(earned ${gain} for {chunks*50} XP of boss damage without powerups congrats spend these on more food for extra power!)")
# fighting the boss
    def fight_round(gs):
          print("\n----- big chungus is ready to fight---")
          dmg = BASE_DMG if gs["hunger"] >= HUNGER_LOW_THRESHOLD else LOW_DMG #when the hunger is low u dont do much dmg
          offensive = False
          if gs["instakill_next"]:
              dmg = gs["boss_hp"]
              offensive = True
              print("u use ur instakill and the ground shakes")
          if gs["power_bonus_next"] > 0:
              print(f"your power stacks surge (+{gs['power_bonus_next']} dmg)!")
              dmg += gs["power_bonus_next"]
              offensive = True
          gs["hunger"] += HUNGER_FIGHT_PLUS
          gs["hunger"] -= HUNGER_FIGHT_MINUS
          if gs["hunger"] < 0:
              gs["hunger"] = 0
          dmg = max(0, min(dmg, gs["boss_hp"]))
          gs["boss_hp"] -= dmg
          print(f"\nyou hit {room['boss room']['boss']} for {dmg}!")
          award_cash(gs, dmg, offensive)
          gs["instakill_next"] = False
          gs["power_bonus_next"] = 0
          if gs["boss_hp"] <= 0:
              print("\nBig Chungus falls in DESPAIR. Congrats u win!!")
              gs["running"] = False
              return
          if random.random() < 0.85: # i did this instead of true or false cus i want 85:15 instead of 5050
              if gs["shield_turns"] > 0:
                  print("big chungus strikes but your shield blocks it!")
                  gs["shield_turns"] -= 1
              else:
                  reduce = gs["defense_amount"] if gs["defense_turns"] > 0 else 0
                  taken = max(0, BOSS_HIT - reduce)
                  gs["hp"] -= taken
                  if reduce > 0:
                      gs["defense_turns"] -= 1
                      if gs["defense_turns"] <= 0:
                          gs["defense_turns"] = 0
                          gs["defense_amount"] = 0
                  print(f"boss smacks you for {taken} damage!" + (f" (defended -{reduce})" if reduce else ""))
          else:
              print("boss hesitates… nothing this time...lucky duck")
          print("-- end of round --")
          check_lose(gs)
# boss room 
    def boss_hint(gs):
        if gs["current_room"] == "boss room":
            print(" hey big chungus is here!!! you can 'fight', or 'inventory' to eat the food you have bought or go 'north', 'south','west','east'")
# main loop
    def main():
        clear()
        intro()
        while game_state["running"]:
            clear()
            hud(game_state)
            if game_state["msg"]:
                print(game_state["msg"])
                game_state["msg"] = ""
            items_here = room.get(game_state["current_room"], {}).get("items", [])
            if items_here and game_state["current_room"] != "boss room":
                print("type 'shop' to see/purchase food here.")
            boss_hint(game_state)
            print("\nwhere do u wanna go: type 'north', 'south', 'east','west")
    
            #input for the directions
            cmd = input("> ").strip().lower()
            if cmd in ("north", "south", "east", "west"):
                move(game_state, cmd)
            elif cmd == "shop":
                if items_here and game_state["current_room"] != "boss room":
                    handle_shop(game_state)
                else:
                    game_state["msg"] = "no shop here"
            elif cmd == "inventory":
                use_inventory(game_state)
                print("nothing here")
            elif cmd == "fight":
                if game_state["current_room"] == "boss room":
                    fight_round(game_state)
                    pause()  # so the cutscene text doesn't disappear instantly
                else:
                    game_state["msg"] = "fight who?? (only in boss room)"
            elif cmd == "run":
                if game_state["current_room"] == "boss room":
                    exits = [d for d in ("north","south","east","west") if d in room['boss room']]
                    if exits:
                        move(game_state, exits[0])
                    else:
                        game_state["msg"] = "nowhere to run!"
                else:
                    game_state["msg"] = "run where to?? (use directions)"
            elif cmd == "quit":
                print("bye thanks for playing")
                break
            else:
                game_state["msg"] = "can't say that pls use directions or 'shop','inventory','fight','run','quit'"
  
  # game loop :)
    if __name__ == "__main__":
        main()


bus_numbers_IR = {
    "Oakhaven": {
        "Streets":["Alderwick", "Tallowgate", "Copperwell", "Bramblegate", "Cinderfell"],
        "Bus Numbers": [17,312,59,86,204],
        },
    "Brimstone": {
        "Streets": ["Veloce", "Solstic", "Kacter", "Wobblebrook", "Vespera"],
        "Bus Numbers": [13,19,57,451,104],
         },
    "Eldermere": {
        "Streets": ["Bumbleway", "Clearpath", "Thistlemane", "Puddleford", "Voidspen"],
        "Bus Numbers": [123,214,672,92,56],
        },
    "Veridia": {
        "Streets": ["Briarwood", "Tumbleweed", "Quilford", "Wingspern", "Golenti"],
        "Bus Numbers": [78,12,53,922,72]
    }


}
catagory = input("Station You Are At (Oakhaven, Brimstone, Eldermere, Veridia): ").strip().title()
print()

if catagory in bus_numbers_IR:
  trains = bus_numbers_IR[catagory]["Bus Numbers"]

  print(f"Train Numbers in {catagory}: {trains}")
  print()


number = int(input(f"Your Train Number {trains}: ").strip())
print()
if number in trains:
  street_list = bus_numbers_IR[catagory]["Streets"]

  print(f"Streets around {catagory}: {street_list}")
  print()

street = input(f"Street You Are At {street_list}: ").strip().title()
print()

while street not in street_list:
    print("That street is not at this station. Try again.")
    street = input(f"Street You Are At {street_list}: ").strip().title()
print()

print(f"All set! Station: {catagory} | Train: {number} | Street: {street}")
print()

meters = float(input("How many meters away is your platform/stop (JUST TYPE NUMBER)? ").strip())
print()
minutes = float(input("How many minutes until your train arrives (JUST TYPE NUMBER)? ").strip())
print()

if minutes <= 0:
    print("Your train is already here or has left!")
else:
    speed_needed = meters / minutes

    if speed_needed <= 85:
        print(f"You can WALK! ({meters}m in {minutes} mins is a comfortable pace.)")
    elif speed_needed <= 160:
        print(f"You need to JOG! ({meters}m in {minutes} mins requires a steady jog.)")
    elif speed_needed <= 300:
        print(f"You have to SPRINT! ({meters}m in {minutes} mins—run as fast as you can!)")
    else:
        print(f"You probably won't make it ({meters}m in {minutes} mins is faster than a full sprint!).")

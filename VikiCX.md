n = int(input("napis cisla"))
sucet =0
for i in range (n):
    sucet = sucet+i
    if sucet%2==0:
        print("sucet je parny",sucet)
else:
    print("sucet nie je parny",sucet)

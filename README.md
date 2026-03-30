# LLD Sequence Diagrams Appendix — All 20 Problems

> Proper sequence diagrams with vertical lifelines, horizontal arrows, return messages (dashed), alt/loop fragments, and notes. Render in any Mermaid-compatible viewer.

---

## P1 — Parking Lot

```
┌────────┐  ┌──────────┐  ┌────────────┐  ┌──────────────┐  ┌────────────┐  ┌────────┐
│ Driver │  │EntryGate │  │ ParkingLot │  │ SpotStrategy │  │ParkingSpot │  │ Ticket │
└───┬────┘  └─────┬────┘  └─────┬──────┘  └──────┬───────┘  └─────┬──────┘  └───┬────┘
    │              │              │                 │                │              │
    │──enter(car)──►              │                 │                │              │
    │              │──parkVehicle(car)──►            │                │              │
    │              │              │──findSpot(floors,CAR)──►          │              │
    │              │              │                 │──isAvailable()──►              │
    │              │              │                 │◄──spot M1-01───│              │
    │              │              │◄──Optional[spot]│                │              │
    │              │              │──parkVehicle(car)────────────────►              │
    │              │              │──new(car,spot)──────────────────────────────────►
    │              │◄──ticket─────│                 │                │              │
    │◄──ticket─────│              │                 │                │              │
    │              │              │                 │                │              │
    │         [ ... time passes ... ]               │                │              │
    │              │              │                 │                │              │
    │──────────────────────────────processExit(ticket)──►            │              │
    │              │              │──checkOut(feeStrategy)──────────────────────────►
    │              │              │◄──payment ₹40───────────────────────────────────│
    │              │              │──removeVehicle()────────────────►              │
    │◄─────────────────────────────receipt ₹40──────│                │              │
    │              │              │                 │                │              │
┌───┴────┐  ┌─────┴────┐  ┌─────┴──────┐  ┌──────┴───────┐  ┌─────┴──────┐  ┌───┴────┐
│ Driver │  │EntryGate │  │ ParkingLot │  │ SpotStrategy │  │ParkingSpot │  │ Ticket │
└────────┘  └──────────┘  └────────────┘  └──────────────┘  └────────────┘  └────────┘
```

**Key Concurrency Note:** `parkVehicle()` is `synchronized` on `ParkingLot`. The `SpotStrategy.findSpot()` call and the actual `spot.parkVehicle()` happen inside one lock — preventing two concurrent entry gates from assigning the same spot.

---

## P2 — BookMyShow (Seat Booking)

```
┌──────┐  ┌──────────────┐  ┌──────┐  ┌──────────┐  ┌─────────┐  ┌─────────┐
│ User │  │BookingService│  │ Show │  │ ShowSeat │  │ Booking │  │ Payment │
└──┬───┘  └──────┬───────┘  └──┬───┘  └────┬─────┘  └────┬────┘  └────┬────┘
   │              │              │            │              │             │
   │──createBooking(user,showId,[A,B])──►     │              │             │
   │              │──getShowSeat(A)──►        │              │             │
   │              │              │──lock()────►              │             │
   │              │              │            │              │             │
   ╔══════════════╧══════════════╪════════════╪══════════════╪═════════════╪═══════╗
   ║ alt  [seat available]       │            │              │             │       ║
   ╟──────────────────────────── │ ────────── │ ──────────── │ ─────────── │ ──────╢
   ║              │◄──true (LOCKED)──────────│              │             │       ║
   ╟──────────────────────────── │ ────────── │ ──────────── │ ─────────── │ ──────╢
   ║ [seat taken]                │            │              │             │       ║
   ╟──────────────────────────── │ ────────── │ ──────────── │ ─────────── │ ──────╢
   ║              │──release() all locked──►  │              │             │       ║
   ║              │◄──IllegalState: unavailable────────────────────────────►       ║
   ╚══════════════╤══════════════╪════════════╪══════════════╪═════════════╪═══════╝
   │              │──getShowSeat(B)──►        │              │             │
   │              │              │──lock()────►              │             │
   │              │◄──true (LOCKED)──────────│              │             │
   │              │──new(user, show, [A,B])───────────────────►            │
   │              │──process(₹500)────────────────────────────────────────►
   │              │◄──COMPLETED───────────────────────────────────────────│
   │              │──confirm(payment)─────────────────────────►            │
   │              │              │──confirm() each seat──────►             │
   │◄──booking CONFIRMED─────────│            │              │             │
   │              │              │            │              │             │
```

---

## P3 — Snake & Ladder (One Turn)

```
┌──────┐  ┌────────┐  ┌──────┐  ┌───────┐
│ Game │  │ Player │  │ Dice │  │ Board │
└──┬───┘  └───┬────┘  └──┬───┘  └───┬───┘
   │           │           │          │
   │──poll() from queue──►  │          │
   │◄──currentPlayer pos=20 │          │
   │──roll()───────────────►│          │
   │◄──6────────────────────│          │
   │                                   │
   │ ╔═══════════════════════════════╗ │
   │ ║ note: newPos = 20 + 6 = 26   ║ │
   │ ╚═══════════════════════════════╝ │
   │                                   │
   │──getFinalPosition(26)─────────────►
   │                                   │
   ╔══╤══════════════════════════════╤═╧═════════╗
   ║  │ alt  [snake at 26]           │           ║
   ╟──│──────────────────────────────│───────────╢
   ║  │◄──5  (26 → 5)────────────────│           ║
   ║  │──moveTo(5)──►                │           ║
   ╟──│──────────────────────────────│───────────╢
   ║  │ [ladder at 26]               │           ║
   ╟──│──────────────────────────────│───────────╢
   ║  │◄──44  (26 → 44)──────────────│           ║
   ║  │──moveTo(44)──►               │           ║
   ╟──│──────────────────────────────│───────────╢
   ║  │ [empty cell]                 │           ║
   ╟──│──────────────────────────────│───────────╢
   ║  │◄──26─────────────────────────│           ║
   ║  │──moveTo(26)──►               │           ║
   ╚══╤══════════════════════════════╤═══════════╝
   │           │           │          │
   │──isWinningPosition(pos)──────────►
   ╔══╤══════════════════════════════╤═╧═════════╗
   ║  │ alt  [wins]                  │           ║
   ╟──│──────────────────────────────│───────────╢
   ║  │◄──true───────────────────────│           ║
   ║  │ [ status = FINISHED ]        │           ║
   ╟──│──────────────────────────────│───────────╢
   ║  │ [continue]                   │           ║
   ╟──│──────────────────────────────│───────────╢
   ║  │──offer() back to queue──►    │           ║
   ╚══╤══════════════════════════════╤═══════════╝
   │           │           │          │
```

---

## P4 — Elevator System (Hall Call)

```
┌───────────┐  ┌──────────────┐  ┌──────────────┐  ┌───────────┐  ┌───────────┐
│ Passenger │  │ElevatorCtrl  │  │ LOOK Strategy│  │ Elevator1 │  │ Elevator2 │
└─────┬─────┘  └──────┬───────┘  └──────┬───────┘  └─────┬─────┘  └─────┬─────┘
      │                │                 │                 │               │
      │──handleExternalRequest(5, UP)──► │                 │               │
      │                │──selectElevator([E1,E2], req)──►  │               │
      │                │                 │──getCurrentFloor() → 3, dir=UP──►
      │                │                 │──getCurrentFloor() → 8, dir=IDLE──────►
      │                │                 │                 │               │
      │                │     ╔═══════════════════════════════════════════╗ │
      │                │     ║ note: E1 score=2 (on way)  E2 score=3    ║ │
      │                │     ╚═══════════════════════════════════════════╝ │
      │                │                 │                 │               │
      │                │◄──Elevator1 (best)────────────────│               │
      │                │──addDestination(5)────────────────►               │
      │                │                 │                 │               │
      │          ╔══════╧════════════════╪═════════════════╪═══════════════╪══════════╗
      │          ║ loop  tick every 1s   │                 │               │          ║
      │          ╟───────────────────────│─────────────────│───────────────│──────────╢
      │          ║      │──step()────────────────────────► │               │          ║
      │          ║      │◄──floor++──────────────────────── │              │          ║
      │          ╚══════╤════════════════╪═════════════════╪═══════════════╪══════════╝
      │                 │                │                  │               │
      │          [ note: arrives floor 5 ]                  │               │
      │                │                 │──openDoors()─────►              │
      │◄──────────────────────────────────Doors OPEN floor 5│              │
      │                │                 │                  │               │
```

---

## P5 — Library Management (Borrow & Return with Fine)

```
┌────────┐  ┌─────────┐  ┌─────────┐  ┌──────────┐  ┌────────────┐  ┌──────────────┐
│ Member │  │ Library │  │ Catalog │  │ BookItem │  │ BookLending│  │ FineStrategy │
└───┬────┘  └────┬────┘  └────┬────┘  └────┬─────┘  └─────┬──────┘  └──────┬───────┘
    │             │             │             │               │                │
    │──borrowBook(member,isbn)──►             │               │                │
    │             │──canBorrow()──►           │               │                │
    │◄──true────── │             │             │               │                │
    │             │──getAvailableCopy(isbn)────►               │                │
    │             │◄──bookItem B001────────────│               │                │
    │             │──checkout()────────────────►               │                │
    │◄──incrementBorrowCount()─── │            │               │                │
    │             │──new(member,item,14d)───────────────────────►               │
    │◄──lending (due Apr 12)───── │            │               │                │
    │             │               │            │               │                │
    │    [ 20 days pass — 6 days overdue ]      │               │                │
    │             │               │            │               │                │
    │──returnBook(lendingId)──────►             │               │                │
    │             │──processReturn(fineStrategy)─────────────────►               │
    │             │               │            │               │──calculateFine(6 days)──►
    │             │               │            │               │◄──₹30──────────────────│
    │             │◄──fine = ₹30──────────────────────────────── │                │
    │             │──returnBook()──────────────►               │                │
    │◄──decrementBorrowCount()─── │            │               │                │
    │             │──checkAndFulfillReservation(isbn) (self)    │                │
    │◄──fine ₹30──│               │            │               │                │
    │             │               │            │               │                │
```

---

## P6 — Ride Sharing (Uber/Ola)

```
┌───────┐  ┌────────────┐  ┌───────────────────┐  ┌────────┐  ┌──────┐  ┌──────────────┐
│ Rider │  │ RideService│  │ NearestDriverStrat │  │ Driver │  │ Ride │  │PricingStrategy│
└───┬───┘  └─────┬──────┘  └─────────┬──────────┘  └───┬────┘  └──┬───┘  └──────┬───────┘
    │             │                   │                  │           │              │
    │──requestRide(rider,dest,ECONOMY)►                  │           │              │
    │             │──findDriver(drivers,pickup,ECONOMY)──►           │              │
    │             │                   │──isAvailable() → true───────►              │
    │             │                   │──distanceTo(pickup) → 1.2km─►              │
    │             │◄──driver (nearest match)──────────────│           │              │
    │             │──accept(driver)────────────────────────────────── ►             │
    │             │                   │                  │──setStatus(ON_TRIP)      │
    │◄──ride ACCEPTED─────────────────│                  │           │              │
    │             │                   │                  │           │              │
    │──startRide(rideId)──────────────►                  │           │              │
    │             │──start()───────────────────────────────────────── ►             │
    │             │                   │                  │           │              │
    │     [ trip in progress ... ]    │                  │           │              │
    │             │                   │                  │           │              │
    │──completeRide(rideId)───────────►                  │           │              │
    │             │──complete(pricingStrategy)──────────────────────── ►            │
    │             │                   │                  │           │──calculateFare(dist,mins,ECONOMY)──►
    │             │                   │                  │           │◄──₹145.50──────────────────────────│
    │             │                   │                  │──setStatus(AVAILABLE)    │
    │◄──receipt ₹145.50───────────────│                  │           │              │
    │             │                   │                  │           │              │
```

---

## P7 — Vending Machine (State Pattern)

```
┌──────────┐  ┌───────────────┐  ┌───────────┐  ┌──────────────┐  ┌─────────────────┐  ┌───────────┐
│ Customer │  │VendingMachine │  │ IdleState │  │ HasMoneyState│  │ProductSelectedSt│  │ Inventory │
└────┬─────┘  └───────┬───────┘  └─────┬─────┘  └──────┬───────┘  └────────┬────────┘  └─────┬─────┘
     │                 │                │                │                    │                 │
     │──insertCoin(20)──►               │                │                    │                 │
     │                 │──insertCoin(machine,20)──►      │                    │                 │
     │                 │◄──addBalance(20), setState(HasMoney)                 │                 │
     │──insertCoin(10)──►               │                │                    │                 │
     │                 │──insertCoin(machine,10)──────── ►                    │                 │
     │                 │◄──addBalance(10)────────────────│                    │                 │
     │──selectProduct(CHIPS)────────────►                │                    │                 │
     │                 │──selectProduct(machine,CHIPS)───►                    │                 │
     │                 │                │──getProduct(CHIPS)──────────────────────────────────── ►
     │                 │                │◄──₹25──────────────────────────────────────────────── │
     │           [ balance(30) >= price(25) ]            │                    │                 │
     │                 │◄──setState(ProductSelected)──── │                    │                 │
     │──dispenseProduct()───────────────►                │                    │                 │
     │                 │──dispenseProduct(machine)───────────────────────────►                  │
     │                 │                │                │                    │──dispense(CHIPS)──►
     │                 │◄──deductBalance(25), resetBalance────────────────────│                 │
     │                 │◄──setState(Idle)────────────────────────────────────── │               │
     │◄──CHIPS + change ₹5─────────────│                │                    │                 │
     │                 │                │                │                    │                 │
```

---

## P8 — LRU Cache (Get + Eviction)

```
┌────────┐  ┌──────────┐  ┌────────────────┐  ┌─────────┐
│ Client │  │ LRUCache │  │DoublyLinkedList │  │ HashMap │
└───┬────┘  └────┬─────┘  └───────┬────────┘  └────┬────┘
    │             │                │                  │
    │     [ Cache: [A,B,C]  capacity=3  A=MRU  C=LRU ]
    │             │                │                  │
    │──get(B)─────►                │                  │
    │             │──get(B)───────────────────────────►
    │             │◄──nodeB (found)───────────────────│
    │             │──removeNode(B)──►                 │
    │             │──insertAtFront(B)►                │
    │     [ Order now: B, A, C ]    │                  │
    │◄──value_B (HIT)──────────────│                  │
    │             │                │                  │
    │──put(D,val)──►               │                  │
    │             │──containsKey(D)───────────────────►
    │             │◄──false (not found)───────────────│
    │     [ full → must evict LRU ] │                  │
    │             │──tail.prev → C (LRU)──►           │
    │             │──removeNode(C)──►                 │
    │             │──remove(C)────────────────────────►
    │             │──insertAtFront(D)►                │
    │             │──put(D, nodeD)────────────────────►
    │     [ Order: D, B, A ]        │                  │
    │             │                │                  │
    │──get(C)─────►                │                  │
    │             │──get(C)───────────────────────────►
    │             │◄──null (C was evicted)────────────│
    │◄──null (MISS)────────────────│                  │
    │             │                │                  │
```

---

## P9 — Hotel Management (Booking to Checkout)

```
┌───────┐  ┌───────┐  ┌──────┐  ┌──────────────┐
│ Guest │  │ Hotel │  │ Room │  │ HotelBooking │
└───┬───┘  └───┬───┘  └──┬───┘  └──────┬───────┘
    │           │          │              │
    │──searchAvailableRooms(DELUXE, dates)►         │
    │           │──isAvailable() for each room──────►
    │           │◄──[room101, room102]───────────── │
    │◄──available rooms list────────────│            │
    │           │          │              │
    │──bookRoom(guest, room101, dates)──► │           │
    │           │──isAvailable() → true──►           │
    │           │──reserve()─────────────►           │
    │           │──new(guest, room101, dates)────────►
    │◄──bookingId│          │              │
    │           │          │              │
    │   [ guest arrives on check-in date ] │
    │           │          │              │
    │──checkIn(bookingId)───►             │
    │           │──checkIn()──────────────►          │
    │           │◄──OCCUPIED─────────────── │        │
    │◄──checked in────────── │             │        │
    │           │            │              │
    │   [ stay period ... ]  │              │
    │           │            │              │
    │──checkOut(bookingId)───► │             │
    │           │──calculateBill()──────────────────►
    │           │◄──₹6000───────────────────────────│
    │           │──checkOut()────────────────────────►
    │           │◄──AVAILABLE, housekeeping=DIRTY────│
    │◄──bill ₹6000──────────── │            │
    │           │              │            │
```

---

## P10 — Splitwise (Equal Split)

```
┌───────┐  ┌───────────────┐  ┌────────────────┐  ┌─────────┐  ┌──────────────┐
│ UserA │  │ ExpenseService│  │ EqualSplitStrat│  │ Expense │  │ BalanceSheet │
└───┬───┘  └───────┬───────┘  └───────┬────────┘  └────┬────┘  └──────┬───────┘
    │               │                  │                 │               │
    │ [ A pays ₹300 dinner — split with B, C ]           │               │
    │               │                  │                 │               │
    │──addExpense(grp,A,300,Dinner,[A,B,C],Equal,{})──►  │               │
    │               │──validate(300,[A,B,C],{})──────────►               │
    │               │◄──OK───────────────────────────────│               │
    │               │──calculateSplits(300,[A,B,C],{})───►               │
    │               │  [ 300 / 3 = ₹100 each ]            │               │
    │               │◄──{A:100, B:100, C:100}─────────── │               │
    │               │──new(A, 300, {splits})──────────────►               │
    │               │──updateBalance(A, {A:100,B:100,C:100})──────────────►
    │               │  [ skip A (payer) — B owes A ₹100, C owes A ₹100 ] │
    │               │◄──balances updated────────────────────────────────── │
    │◄──expense added│                 │                 │               │
    │               │                  │                 │               │
    │──printBalances()─────────────────►                 │               │
    │               │──printBalances(names)───────────────────────────────►
    │◄──B owes A ₹100 | C owes A ₹100──────────────────────────────────── │
    │               │                  │                 │               │
```

---

## P11 — KYC Service (Full Pipeline)

```
┌──────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌─────────┐  ┌────────────┐  ┌────────────┐
│ Customer │  │KYCService │  │DocComplete│  │ DocExpiry │  │ DocAuth │  │RiskScoring │  │AutoApproval│
└────┬─────┘  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘  └────┬────┘  └─────┬──────┘  └─────┬──────┘
     │               │               │               │              │              │               │
     │──initiateKYC(customer)──────── ►              │              │              │               │
     │◄──applicationId — INITIATED── │               │              │              │               │
     │──submitDocument(aadhaar)──────►               │              │              │               │
     │◄──DOCUMENTS_SUBMITTED─────────│               │              │              │               │
     │──submitDocument(pan)──────────►               │              │              │               │
     │──triggerVerification(appId)───►               │              │              │               │
     │               │──handle(app)──────────────────►              │              │               │
     │               │◄──hasDocument(AADHAAR,PAN) → PASS────────────│              │               │
     │               │               │──handle(app)──►              │              │               │
     │               │               │◄──expiry check → PASS────────│              │               │
     │               │               │               │──handle(app)──►             │               │
     │               │               │               │◄──transitionTo(UNDER_VER)── │               │
     │               │               │               │◄──validate docs → PASS───── │               │
     │               │               │               │              │──handle(app)──►              │
     │               │               │               │              │◄──calculateRisk → LOW──────── │
     │               │               │               │              │              │──handle(app)───►
     │               │               │               │              │              │◄──transitionTo(APPROVED)
     │◄──KYC APPROVED────────────────────────────────────────────────────────────── │               │
     │               │               │               │              │              │               │
```

---

## P12 — Metering Service (Quota Enforcement + Reset)

```
┌─────────┐  ┌────────────────┐  ┌──────────────┐  ┌───────────────┐  ┌────────────────┐
│ UserApp │  │ MeteringService│  │ FeatureUsage │  │ AlertObserver │  │ ResetScheduler │
└────┬────┘  └───────┬────────┘  └──────┬───────┘  └───────┬───────┘  └───────┬────────┘
     │                │                  │                   │                   │
     │  [ free plan — PDF_EXPORT limit = 5 ]                 │                   │
     │                │                  │                   │                   │
     │  ╔══════════════╧══════════════════╪═══════════════════╪═══════════════════╪═════════╗
     │  ║ loop  attempts 1..5             │                   │                   │         ║
     │  ╟─────────────────────────────────│───────────────────│───────────────────│─────────╢
     │  ║──checkAndRecord(U1,PDF_EXPORT)──►                   │                   │         ║
     │  ║               │──canUse() → true──────────────────── ►                 │         ║
     │  ║               │──increment()──────────────────────── ►                 │         ║
     │  ║◄──allowed, remaining──────────── │                  │                   │         ║
     │  ╚══════════════╤══════════════════╪═══════════════════╪═══════════════════╪═════════╝
     │                 │                  │                   │                   │
     │──checkAndRecord(U1,PDF_EXPORT)──── ►                   │                   │
     │                 │──canUse() → false (5/5)──────────────►                  │
     │                 │──onUsageEvent(denied)──────────────────►                 │
     │                 │◄──ALERT logged─────────────────────────│                 │
     │◄──denied — quota exceeded──────────│                  │                   │
     │                 │                  │                   │                   │
     │             [ midnight reset ]      │                   │                   │
     │                 │◄──resetDailyQuotas()──────────────────────────────────── │
     │                 │──removeIf key ends with yesterday (self)                 │
     │                 │                  │                   │                   │
     │──checkAndRecord(U1,PDF_EXPORT)──── ►                   │                   │
     │                 │──new fresh FeatureUsage entry─────────►                  │
     │◄──allowed, remaining=4─────────────│                  │                   │
     │                 │                  │                   │                   │
```

---

## P13 — Job Scheduler (Schedule + Execute + Retry)

```
┌─────┐  ┌────────────┐  ┌───────────────┐  ┌────────────┐  ┌──────────────┐  ┌─────┐
│ App │  │JobScheduler│  │ PriorityQueue │  │ WorkerPool │  │ ScheduledJob │  │ Job │
└──┬──┘  └─────┬──────┘  └───────┬───────┘  └─────┬──────┘  └──────┬───────┘  └──┬──┘
   │            │                 │                 │                 │              │
   │──schedule(reportJob, FixedRate(10s), RETRY_3)──►                │              │
   │            │──new(job,trigger,retryPolicy)──────────────────────►              │
   │            │──offer(scheduledJob)────────────── ►               │              │
   │◄──jobId────│                 │                 │                 │              │
   │            │                 │                 │                 │              │
   │   [ dispatcher ticks every 1s ]                │                 │              │
   │            │                 │                 │                 │              │
   │            │──peek → isReadyToRun() = true─────►                │              │
   │            │──poll()──────────────────────────── ►              │              │
   │            │──submit(executeJob)───────────────────────────────── ►             │
   │            │                 │──markRunning()──────────────────── ►             │
   │            │                 │──execute()────────────────────────────────────── ►
   │            │                 │                 │                 │              │
   │            ╔═════════════════╪═════════════════╪═════════════════╪══════════════╪═══╗
   │            ║ alt  [success]  │                 │                 │              │   ║
   │            ╟─────────────────│─────────────────│─────────────────│──────────────│───╢
   │            ║                 │◄──OK─────────────────────────────────────────────│   ║
   │            ║                 │──markCompleted()────────────────── ►             │   ║
   │            ║                 │──advance() nextFire+=10s────────── ►             │   ║
   │            ║                 │──offer() re-enqueue──────────────── ►            │   ║
   │            ╟─────────────────│─────────────────│─────────────────│──────────────│───╢
   │            ║ [failure]       │                 │                 │              │   ║
   │            ╟─────────────────│─────────────────│─────────────────│──────────────│───╢
   │            ║                 │◄──Exception───────────────────────────────────── │   ║
   │            ║                 │──markFailed(error)──────────────── ►             │   ║
   │            ║         [ retryCount=1, status=RETRYING ]           │              │   ║
   │            ║                 │──offer() for retry───────────────── ►            │   ║
   │            ╚═════════════════╪═════════════════╪═════════════════╪══════════════╪═══╝
   │            │                 │                 │                 │              │
```

---

## P14 — API Rate Limiter (Token Bucket)

```
┌────────┐  ┌────────────────┐  ┌──────────────────┐  ┌─────────────┐
│ Client │  │ RateLimiterSvc │  │ TokenBucketAlgo  │  │ TokenBucket │
└───┬────┘  └───────┬────────┘  └────────┬──────────┘  └──────┬──────┘
    │                │                    │                     │
    │  [ capacity=3  tokens=3 (full) ]    │                     │
    │                │                    │                     │
    │──checkLimit(user-1, /api/export)────►                     │
    │                │──isAllowed(scopedKey, rule)──────────────►
    │                │                    │──computeIfAbsent → bucket──►
    │                │                    │                     │──refill() → no time elapsed
    │                │                    │                     │──tokens=3, consume → tokens=2
    │                │◄──allowed remaining=2────────────────────────────────────────────── │
    │◄──allowed=true, remaining=2─────────│                    │                     │
    │                │                    │                     │
    │  [ 2 more rapid requests ]          │                     │
    │──checkLimit(user-1, /api/export)────►                     │
    │                │                    │                     │──tokens=1, consume → tokens=0
    │◄──allowed=true, remaining=0─────────│                    │                     │
    │                │                    │                     │
    │──checkLimit(user-1, /api/export)────►                     │
    │                │                    │                     │──tokens ~0 < 1 → DENY
    │                │◄──denied retryAfter=5s────────────────────────────────────────── │
    │◄──allowed=false, retry in 5s────────│                    │                     │
    │                │                    │                     │
```

---

## P15 — Notification Service (CRITICAL Multi-Channel)

```
┌───────────┐  ┌──────────────┐  ┌───────────────┐  ┌──────────────┐  ┌────────────┐  ┌────────────┐
│ TriggerSvc│  │ NotifService │  │ RoutingStrat  │  │ EmailHandler │  │ SMSHandler │  │ PushHandler│
└─────┬─────┘  └──────┬───────┘  └───────┬───────┘  └──────┬───────┘  └─────┬──────┘  └─────┬──────┘
      │                │                  │                  │                 │               │
      │──send(notification[CRITICAL,U1])──►                 │                 │               │
      │                │──asyncExecutor.submit(dispatch) (self)               │               │
      │                │──determineChannels(CRITICAL,pref)───►                │               │
      │        [ CRITICAL → all channels, ignore DND ]       │                │               │
      │                │◄──[EMAIL, SMS, PUSH]─────────────── │                │               │
      │                │──send(notification,email)────────────►               │               │
      │                ╔════════════════════════════════════════════════════════╧═══════════════╧═══╗
      │                ║ alt  [success]               │                        │               │   ║
      │                ╟──────────────────────────────│────────────────────────│───────────────│───╢
      │                ║◄──true──────────────────────────────────────────────── │               │   ║
      │                ╟──────────────────────────────│────────────────────────│───────────────│───╢
      │                ║ [fail → retry]               │                        │               │   ║
      │                ╟──────────────────────────────│────────────────────────│───────────────│───╢
      │                ║◄──false──────────────────────────────────────────────── │              │   ║
      │                ║  [ RETRYING attempt 1 — backoff 2s ]                   │               │   ║
      │                ║──send() retry───────────────────────────────────────── ►               │   ║
      │                ║◄──true────────────────────────────────────────────────── │             │   ║
      │                ╚════════════════════════════════════════════════════════════╤═══════════╤═══╝
      │                │──send(notification,phone)──────────────────────────────── ►            │
      │                │◄──true─────────────────────────────────────────────────── │            │
      │                │──send(notification,token)──────────────────────────────────────────────►
      │                │◄──true─────────────────────────────────────────────────────────────────│
      │                │                  │                  │                 │               │
```

---

## P16 — Chess Game (Move Validation)

```
┌─────────────┐  ┌───────────┐  ┌───────┐  ┌──────┐  ┌──────┐
│ WhitePlayer │  │ ChessGame │  │ Board │  │ Pawn │  │ King │
└──────┬──────┘  └─────┬─────┘  └───┬───┘  └──┬───┘  └──┬───┘
       │                │            │           │          │
       │──makeMove(e2, e4)───────────►           │          │
       │                │──getPiece(e2) → whitePawn──────── ►
       │                │──getLegalMoves(e2) (self)          │
       │                │──getPossibleMoves(e2,board)────────►
       │                │◄──candidates: [e3, e4]─────────── │
       │                │                                    │
       │          ╔══════╧════════════════════════════════════╧══════════╗
       │          ║ loop  simulate each candidate            │           ║
       │          ╟───────────────────────────────────────────│──────────╢
       │          ║      │──setPiece(e4,pawn); setPiece(e2,null)──────── ►
       │          ║      │──findKing(WHITE) → e1──────────────►          │
       │          ║      │──isUnderAttack(e1, BLACK) → false──►          │
       │          ║      │──undo simulation───────────────────►          │
       │          ║      │──e4 added to legalMoves (self)     │          │
       │          ╚══════╤════════════════════════════════════╪══════════╝
       │                 │            │           │          │
       │                 │──execute: setPiece(e4,pawn)───────►           │
       │                 │──markMoved()──────────────────────►           │
       │                 │──isInCheck(BLACK) → false (self)   │          │
       │                 │──currentTurn = BLACK (self)         │          │
       │◄──Move(pawn e2→e4)──────────│           │          │
       │                 │            │           │          │
```

---

## P17 — ATM Machine (Withdrawal Flow)

```
┌──────────┐  ┌─────┐  ┌──────────┐  ┌────────────────┐  ┌─────────────┐  ┌─────────────────┐  ┌─────────────┐
│ Customer │  │ ATM │  │IdleState │  │CardInsertedSt  │  │PinVerifiedSt│  │TxnInProgressSt  │  │ BankService │
└────┬─────┘  └──┬──┘  └────┬─────┘  └───────┬────────┘  └──────┬──────┘  └────────┬────────┘  └──────┬──────┘
     │            │           │                │                   │                   │                  │
     │──insertCard(card)──────►               │                   │                   │                  │
     │            │──insertCard(atm,card)──────►                   │                   │                  │
     │            │           │──card.isValid() → true             │                   │                  │
     │            │◄──setState(CardInserted)────│                   │                   │                  │
     │◄──Enter PIN│           │                │                   │                   │                  │
     │──enterPin(1234)─────────►               │                   │                   │                  │
     │            │──enterPin(atm,1234)─────────►                  │                   │                  │
     │            │           │                │──verifyPin(1234) → true                │                  │
     │            │◄──setState(PinVerified)─────│                   │                   │                  │
     │◄──PIN OK — select transaction────────────│                   │                   │                  │
     │──withdraw(5000)─────────►               │                   │                   │                  │
     │            │──withdraw(atm,5000)──────────────────────────── ►                  │                  │
     │            │◄──setState(TxnInProgress)────────────────────── │                  │                  │
     │            │──withdraw(atm,5000)───────────────────────────────────────────────► │                 │
     │            │           │                │                   │──withdraw(accountId,5000)──────────── ►
     │            │           │                │                   │◄──true (success)────────────────────── │
     │            │◄──dispenseCash(5000)──────────────────────────────────────────────── │                 │
     │◄──₹5000 dispensed───────│               │                   │                   │                  │
     │──cancel()───────────────►               │                   │                   │                  │
     │            │──cancel(atm)───────────────────────────────────►                   │                  │
     │            │◄──ejectCard(), setState(Idle)──────────────────── │                │                  │
     │◄──Card ejected. Goodbye.│               │                   │                   │                  │
     │            │             │               │                   │                   │                  │
```

---

## P18 — E-commerce Order Management

```
┌──────────┐  ┌──────────────┐  ┌──────────────────┐  ┌──────┐  ┌───────┐
│ Customer │  │ OrderService │  │ InventoryService  │  │ Cart │  │ Order │
└────┬─────┘  └──────┬───────┘  └─────────┬─────────┘  └──┬───┘  └───┬───┘
     │                │                    │                │           │
     │──addItem(product, qty=2)───────────────────────────── ►         │
     │◄──cart updated───────────────────────────────────────── │       │
     │──placeOrder(cart)───────────────────►                  │       │
     │                │──getItems()───────────────────────────►       │
     │                │──reserveStock([item1, item2])──────────►       │
     │                │                    │──check all → deduct stock  │
     │                │◄──true (reserved)─────────────────────│       │
     │                │──new(customerId, items, total)──────────────────►
     │                │◄──PENDING_PAYMENT───────────────────────────── │
     │◄──orderId───────│                   │                │           │
     │──confirmPayment(orderId)────────────►                │           │
     │                │──transitionStatus(PAYMENT_CONFIRMED)────────────►
     │                │──transitionStatus(PROCESSING)───────────────────►
     │                │──shipOrder(orderId, TRK-999)─────────────────── ►
     │                │                    │                │──assignTracking + SHIPPED
     │                │──deliverOrder(orderId)──────────────────────────►
     │                │                    │                │──transitionStatus(DELIVERED)
     │◄──Delivered────────────────────────── │                │           │
     │                │                    │                │           │
     ╔═════════════════╧════════════════════╪════════════════╪═══════════╪══════════╗
     ║ alt  [customer cancels before ship]   │                │           │          ║
     ╟─────────────────────────────────────── │────────────────│───────────│──────────╢
     ║──cancelOrder(orderId)──────────────────►                │           │          ║
     ║               │──transitionStatus(CANCELLED)────────────────────── ►          ║
     ║               │──releaseStock(order.items)──────────────►          │          ║
     ║               │◄──stock restored──────────────────────── │         │          ║
     ╚═════════════════╤════════════════════╪════════════════╪═══════════╪══════════╝
     │                │                    │                │           │
```

---

## P19 — Log Aggregation & Alerting

```
┌────────────┐  ┌────────┐  ┌──────────────┐  ┌────────┐  ┌───────────────┐  ┌──────────────┐  ┌───────────┐
│ PaymentSvc │  │ Logger │  │ LogAggregator│  │ Buffer │  │BackgroundThread│  │ ConsoleRoute │  │ AlertRoute│
└─────┬──────┘  └───┬────┘  └──────┬───────┘  └───┬────┘  └───────┬────────┘  └──────┬───────┘  └─────┬─────┘
      │              │               │               │               │                  │                │
      │──error('Payment timeout',ex)──►              │               │                  │                │
      │              │──ingest(LogEntry[ERROR,payment-svc])──────────►                  │                │
      │              │               │──offer(entry)─►               │                  │                │
      │◄──(async, returns immediately)│               │               │                  │                │
      │              │               │               │               │                  │                │
      │              │               │               │──poll(100ms)──►                  │                │
      │              │               │               │◄──logEntry[ERROR]────────────────│                │
      │              │               │               │               │──process(entry)───►               │
      │              │               │               │               │                  │──LevelFilter: ERROR >= ERROR → pass
      │              │               │               │               │◄──printed to console──────────────│
      │              │               │               │               │──process(entry)────────────────────►
      │              │               │               │               │                  │                │──LevelFilter: ERROR < FATAL → skip
      │              │               │               │               │◄──filtered out──────────────────── │
      │              │               │               │               │                  │                │
      │   [ fatal error occurs ]      │               │               │                  │                │
      │              │               │               │               │                  │                │
      │──fatal('DB pool exhausted',ex)►              │               │                  │                │
      │              │──ingest(LogEntry[FATAL])────────────────────── ►                 │                │
      │              │               │               │──poll → FATAL entry──────────────►                │
      │              │               │               │               │──process(entry)────────────────────►
      │              │               │               │               │                  │                │──FATAL >= FATAL → rule.trigger()
      │              │               │               │               │◄──PagerDuty alerted────────────────│
      │              │               │               │               │                  │                │
```

---

## P20 — Distributed Cache (Miss → Evict → Invalidate → Refresh)

```
┌────────┐  ┌──────────────┐  ┌──────────────┐  ┌────────────┐  ┌─────────────────────┐
│ Client │  │ CacheManager │  │ EvictionPolicy│  │ DataSource │  │ InvalidationListener│
└───┬────┘  └──────┬───────┘  └──────┬────────┘  └─────┬──────┘  └──────────┬──────────┘
    │               │                 │                  │                     │
    │  [ Cache full capacity=3  keys=[A,B,C] ]           │                     │
    │               │                 │                  │                     │
    │──get(user:42)──►                │                  │                     │
    │               │──store.get → null (self)           │                     │
    │     [ MISS ]  │                 │                  │                     │
    │               │──load(user:42)──────────────────── ►                     │
    │               │◄──Abhishek Goyal───────────────────│                     │
    │               │──put(user:42, val, ttl=-1) (self)  │                     │
    │     [ must evict before insert ]│                  │                     │
    │               │──selectEvictionKey(store)──────────►                     │
    │               │                 │──min(lastAccessTime) → C (LRU)         │
    │               │◄──C─────────────│                  │                     │
    │               │──store.remove(C) (self)            │                     │
    │               │──onInvalidation(C, EVICTION)────────────────────────────►
    │               │──store.put(user:42, entry) (self)  │                     │
    │◄──Abhishek Goyal (loaded from DB)─────────────────── │                   │
    │               │                 │                  │                     │
    │──invalidate(user:42, UPDATE)────►                  │                     │
    │               │──store.remove(user:42) (self)      │                     │
    │               │──onInvalidation(user:42, UPDATE)────────────────────────►
    │◄──invalidated──│                 │                  │                     │
    │               │                 │                  │                     │
    │──get(user:42)──►                │                  │                     │
    │               │──store.get → null (MISS after invalidation)              │
    │               │──load(user:42) → fresh value───────►                     │
    │◄──refreshed value──────────────── │                │                     │
    │               │                 │                  │                     │
```

---

## Sequence Diagram Legend

```
Notation used across all 20 diagrams:

Actor boxes          ┌──────┐
                     │ Name │   — participants with vertical lifelines below
                     └──┬───┘

Vertical lifeline    │          — dashed line representing object's lifetime
                     │
                     │

Synchronous call     ──label──►   — solid arrow (calling another participant)

Return message       ◄──label──   — dashed arrow (response back)

Self-call            │──label──►  — arrow loops back to same lifeline
                     │◄──────────

Note / annotation    ╔══════════════════════════════╗
                     ║ note: explanation text here  ║
                     ╚══════════════════════════════╝

alt / opt fragment   ╔════════════════════════╗
                     ║ alt  [condition]        ║  — branching behavior
                     ╟─────────────────────────╢  — dashed line = else
                     ║ [else condition]        ║
                     ╚════════════════════════╝

loop fragment        ╔════════════════════════╗
                     ║ loop  [condition]       ║  — repeated behavior
                     ╚════════════════════════╝
```

---

# LLD Class Diagrams Appendix — All 20 Problems

> ASCII box-style class diagrams. Each box shows class name, fields, and methods. Relationships shown with arrows. Paste at end of your guide.

---

## Legend

```
┌─────────────────────────┐
│     ClassName           │  ← class name (bold header)
├─────────────────────────┤
│ - field: Type           │  ← fields  (- private, + public, # protected)
├─────────────────────────┤
│ + method(): ReturnType  │  ← methods
└─────────────────────────┘

Relationships:
  ──────►   association (uses / has reference)
  ━━━━━━►   dependency
  ──────◆   composition (strong ownership, child dies with parent)
  ──────◇   aggregation (weak ownership, child lives independently)
  ──────▷   inheritance (is-a)
  - - -▷    implements interface
  <<interface>>   interface stereotype
  <<abstract>>    abstract class stereotype
  <<enum>>        enumeration
```

---

## P1 — Parking Lot

```
                    ┌─────────────────────────────────────┐
                    │          <<interface>>               │
                    │       ParkingFeeStrategy             │
                    ├─────────────────────────────────────┤
                    │ + calculateFee(mins, type): double   │
                    └─────────────────────────────────────┘
                                     △
                                     │ implements
                    ┌─────────────────────────────────────┐
                    │         HourlyFeeStrategy            │
                    ├─────────────────────────────────────┤
                    │ - RATES: Map<VehicleType, Double>    │
                    ├─────────────────────────────────────┤
                    │ + calculateFee(mins, type): double   │
                    └─────────────────────────────────────┘

                    ┌─────────────────────────────────────┐
                    │          <<interface>>               │
                    │      SpotAssignmentStrategy          │
                    ├─────────────────────────────────────┤
                    │ + findSpot(floors, type): Optional   │
                    └─────────────────────────────────────┘
                                     △
                                     │ implements
                    ┌─────────────────────────────────────┐
                    │         NearestSpotStrategy          │
                    ├─────────────────────────────────────┤
                    │ + findSpot(floors, type): Optional   │
                    └─────────────────────────────────────┘

┌──────────────────────────────────────────┐
│             ParkingLot  <<Singleton>>    │
├──────────────────────────────────────────┤
│ - instance: ParkingLot (static)          │
│ - name: String                           │
│ - floors: List<ParkingFloor>             │
│ - assignmentStrategy: SpotAssignment..  │
│ - feeStrategy: ParkingFeeStrategy        │
│ - activeTickets: Map<String, Ticket>     │
├──────────────────────────────────────────┤
│ + getInstance(...): ParkingLot           │
│ + parkVehicle(v): ParkingTicket          │
│ + processExit(t): Payment                │
│ + isFull(): boolean                      │
│ + totalAvailable(): long                 │
└──────────────────────────────────────────┘
         │ 1                    │
         │ composition          │ uses
         ▼ *                    ▼
┌──────────────────────┐    ┌───────────────────────────────┐
│    ParkingFloor       │    │         ParkingTicket          │
├──────────────────────┤    ├───────────────────────────────┤
│ - floorId: String    │    │ - ticketId: String             │
│ - spots: List<Spot>  │    │ - vehicle: Vehicle             │
├──────────────────────┤    │ - spot: ParkingSpot            │
│ + getAvailableSpot() │    │ - entryTime: LocalDateTime     │
│ + getAvailableCount()│    │ - payment: Payment             │
└──────────────────────┘    ├───────────────────────────────┤
         │ 1                 │ + checkOut(strategy): void    │
         │ composition       └───────────────────────────────┘
         ▼ *
┌──────────────────────┐
│     ParkingSpot       │
├──────────────────────┤
│ - spotId: String      │
│ - spotType: SpotType  │
│ - status: SpotStatus  │
│ - parkedVehicle: Veh  │
├──────────────────────┤
│ + isAvailable(): bool │
│ + parkVehicle(v)      │
│ + removeVehicle()     │
│ + canFit(type): bool  │
└──────────────────────┘

┌──────────────────────┐
│   Vehicle <<abstract>>│
├──────────────────────┤
│ # licensePlate: String│
│ # type: VehicleType   │
├──────────────────────┤
│ + getType()           │
│ + getLicensePlate()   │
└──────────────────────┘
          △
          │ inherits
    ┌─────┼──────┐
    ▼     ▼      ▼
┌──────┐ ┌────┐ ┌───────┐
│ Car  │ │Bike│ │ Truck │
└──────┘ └────┘ └───────┘

┌──────────────────────┐    ┌──────────────────────┐
│      EntryGate        │    │       ExitGate        │
├──────────────────────┤    ├──────────────────────┤
│ - gateId: String      │    │ - gateId: String      │
│ - parkingLot: Lot     │    │ - parkingLot: Lot     │
├──────────────────────┤    ├──────────────────────┤
│ + enter(v): Ticket    │    │ + exit(t): Payment    │
└──────────────────────┘    └──────────────────────┘
```

---

## P2 — BookMyShow

```
┌──────────────────────────────────┐
│    BookingService <<Singleton>>  │
├──────────────────────────────────┤
│ - instance: BookingService       │
│ - shows: Map<String, Show>       │
├──────────────────────────────────┤
│ + getInstance(): BookingService  │
│ + addShow(show): void            │
│ + createBooking(user,showId,     │
│     seatIds): Booking            │
│ + cancelBooking(booking): void   │
└──────────────────────────────────┘
              │ manages
              ▼
┌──────────────────────────────────┐
│              Show                │
├──────────────────────────────────┤
│ - showId: String                 │
│ - movie: Movie                   │
│ - screen: Screen                 │
│ - startTime: LocalDateTime       │
│ - showSeats: Map<String,ShowSeat>│
├──────────────────────────────────┤
│ + getShowSeat(seatId): Optional  │
│ + getAvailableSeats(): List      │
└──────────────────────────────────┘
    │ ref to          │ 1 composition *
    ▼                 ▼
┌────────────┐   ┌──────────────────────────┐
│   Movie    │   │        ShowSeat           │
├────────────┤   ├──────────────────────────┤
│ - movieId  │   │ - seat: Seat             │
│ - title    │   │ - status: SeatStatus     │
│ - duration │   │ - price: double          │
└────────────┘   ├──────────────────────────┤
                 │ + lock(): boolean         │
                 │ + confirm(): void         │
                 │ + release(): void         │
                 │ + isAvailable(): boolean  │
                 └──────────────────────────┘
                           │ wraps
                           ▼
                 ┌──────────────────────────┐
                 │          Seat            │
                 ├──────────────────────────┤
                 │ - seatId: String         │
                 │ - row: int               │
                 │ - col: int               │
                 │ - seatType: SeatType     │
                 └──────────────────────────┘

┌──────────────────────────────────┐
│            Booking               │
├──────────────────────────────────┤
│ - bookingId: String              │
│ - user: User                     │
│ - show: Show                     │
│ - tickets: List<Ticket>          │
│ - status: BookingStatus          │
│ - payment: Payment               │
├──────────────────────────────────┤
│ + getTotalAmount(): double       │
│ + confirm(payment): void         │
│ + cancel(): void                 │
└──────────────────────────────────┘

┌──────────────────────────────────┐
│              User                │
├──────────────────────────────────┤
│ - userId: String                 │
│ - name: String                   │
│ - email: String                  │
│ - bookings: List<Booking>        │
├──────────────────────────────────┤
│ + addBooking(b): void            │
└──────────────────────────────────┘
```

---

## P3 — Snake & Ladder

```
┌──────────────────────────────────┐
│             Game                 │
├──────────────────────────────────┤
│ - board: Board                   │
│ - dice: Dice                     │
│ - playerQueue: Queue<Player>     │
│ - status: GameStatus             │
│ - winner: Player                 │
├──────────────────────────────────┤
│ + start(): void                  │
│ + playTurn(): void               │
│ + play(): void                   │
│ + getWinner(): Player            │
└──────────────────────────────────┘
   │ has-a       │ has-a      │ has-a
   ▼             ▼            ▼
┌──────────┐ ┌────────┐  ┌────────────────────────┐
│  Board   │ │  Dice  │  │         Player          │
├──────────┤ ├────────┤  ├────────────────────────┤
│ - size   │ │ - num  │  │ - playerId: String      │
│ - entity │ │   Dice │  │ - name: String          │
│   Map    │ ├────────┤  │ - currentPosition: int  │
├──────────┤ │+roll() │  ├────────────────────────┤
│+getFinal │ └────────┘  │ + moveTo(int): void     │
│ Position │             └────────────────────────┘
│+isWinning│
└──────────┘
     │ 1 composition *
     ▼
┌──────────────────────────┐
│   BoardEntity <<abstract>>│
├──────────────────────────┤
│ # start: int             │
│ # end: int               │
├──────────────────────────┤
│ # validatePositions()    │
│ + getStart(): int        │
│ + getEnd(): int          │
└──────────────────────────┘
            △
            │ inherits
      ┌─────┴──────┐
      ▼             ▼
┌───────────┐  ┌──────────┐
│   Snake   │  │  Ladder  │
├───────────┤  ├──────────┤
│ head > tail│  │bottom<top│
└───────────┘  └──────────┘
```

---

## P4 — Elevator System

```
┌──────────────────────────────────────┐
│     ElevatorController <<Singleton>> │
├──────────────────────────────────────┤
│ - instance: ElevatorController       │
│ - elevators: List<Elevator>          │
│ - strategy: ElevatorSchedulingStrat  │
├──────────────────────────────────────┤
│ + getInstance(...): ElevatorController│
│ + handleExternalRequest(floor, dir)  │
│ + handleInternalRequest(id, floor)   │
│ + tick(): void                       │
└──────────────────────────────────────┘
      │ 1 composition *     │ uses
      ▼                     ▼
┌──────────────────────┐   ┌───────────────────────────────┐
│       Elevator        │   │  ElevatorSchedulingStrategy   │
├──────────────────────┤   │         <<interface>>          │
│ - elevatorId: String  │   ├───────────────────────────────┤
│ - currentFloor: int   │   │ + selectElevator(list, req)   │
│ - direction: Direction│   └───────────────────────────────┘
│ - status: ElevStatus  │                  △
│ - destinations:TreeSet│                  │ implements
├──────────────────────┤   ┌───────────────────────────────┐
│ + addDestination(int) │   │     LOOKSchedulingStrategy    │
│ + step(): void        │   ├───────────────────────────────┤
│ + distanceTo(): int   │   │ + selectElevator(list, req)   │
└──────────────────────┘   │ - calculateScore(elev, req)   │
                            └───────────────────────────────┘

┌──────────────────────────────────┐
│         ElevatorRequest          │
├──────────────────────────────────┤
│ - floor: int                     │
│ - direction: Direction           │
│ - type: RequestType              │
├──────────────────────────────────┤
│ + external(floor, dir) <<static>>│
│ + internal(floor) <<static>>     │
└──────────────────────────────────┘

  <<enum>>          <<enum>>          <<enum>>
┌──────────┐    ┌─────────────┐    ┌──────────────┐
│Direction │    │ElevatorStatus│    │ RequestType  │
├──────────┤    ├─────────────┤    ├──────────────┤
│ UP       │    │ IDLE        │    │ EXTERNAL     │
│ DOWN     │    │ MOVING      │    │ INTERNAL     │
│ IDLE     │    │ DOORS_OPEN  │    └──────────────┘
└──────────┘    │ MAINTENANCE │
                └─────────────┘
```

---

## P5 — Library Management

```
┌──────────────────────────────────┐
│       Library <<Singleton>>      │
├──────────────────────────────────┤
│ - instance: Library              │
│ - catalog: Catalog               │
│ - fineStrategy: FineStrategy     │
│ - activeLendings: Map            │
│ - reservations: Map              │
├──────────────────────────────────┤
│ + borrowBook(member,isbn)        │
│ + returnBook(lendingId): double  │
│ + reserveBook(member,isbn)       │
└──────────────────────────────────┘
    │ has-a              │ uses
    ▼                    ▼
┌──────────────────┐   ┌──────────────────────────┐
│     Catalog       │   │     FineStrategy          │
├──────────────────┤   │      <<interface>>         │
│ - booksByIsbn    │   ├──────────────────────────┤
│ - booksByAuthor  │   │ + calculateFine(days)     │
│ - itemsByIsbn    │   └──────────────────────────┘
├──────────────────┤                △
│ + findByIsbn()   │                │ implements
│ + searchByTitle()│   ┌──────────────────────────┐
│ + getAvailable   │   │    PerDayFineStrategy     │
│   Copy()         │   ├──────────────────────────┤
└──────────────────┘   │ - FINE_PER_DAY = 5.0     │
    │ contains          │ + calculateFine(days)     │
    ▼                   └──────────────────────────┘
┌──────────────────┐
│      Book         │   ← metadata (ISBN, title, author)
├──────────────────┤
│ - isbn: String   │
│ - title: String  │
│ - author: String │
└──────────────────┘
    │ 1 : many physical copies
    ▼
┌──────────────────────────┐
│        BookItem           │  ← physical copy with barcode
├──────────────────────────┤
│ - barcode: String        │
│ - book: Book             │
│ - status: BookStatus     │
│ - location: String       │
├──────────────────────────┤
│ + isAvailable(): boolean │
│ + checkout(): void       │
│ + returnBook(): void     │
└──────────────────────────┘

┌──────────────────────────┐
│          Member           │
├──────────────────────────┤
│ - memberId: String       │
│ - name: String           │
│ - status: MemberStatus   │
│ - borrowedCount: int     │
│ - MAX_BORROW_LIMIT = 5   │
├──────────────────────────┤
│ + canBorrow(): boolean   │
│ + incrementBorrowCount() │
│ + decrementBorrowCount() │
└──────────────────────────┘

┌──────────────────────────┐
│       BookLending         │
├──────────────────────────┤
│ - lendingId: String      │
│ - member: Member         │
│ - bookItem: BookItem     │
│ - borrowDate: LocalDate  │
│ - dueDate: LocalDate     │
│ - returnDate: LocalDate  │
├──────────────────────────┤
│ + processReturn(strat)   │
│ + isOverdue(): boolean   │
└──────────────────────────┘

┌──────────────────────────┐
│       Reservation         │
├──────────────────────────┤
│ - reservationId: String  │
│ - member: Member         │
│ - book: Book             │
│ - status: ReservStatus   │
├──────────────────────────┤
│ + fulfill(): void        │
│ + cancel(): void         │
└──────────────────────────┘
```

---

## P6 — Ride Sharing (Uber / Ola)

```
┌──────────────────────────────────┐
│      RideService <<Singleton>>   │
├──────────────────────────────────┤
│ - instance: RideService          │
│ - allDrivers: List<Driver>       │
│ - matchingStrategy               │
│ - pricingStrategy                │
│ - activeRides: Map<String, Ride> │
├──────────────────────────────────┤
│ + requestRide(rider,dest,type)   │
│ + startRide(rideId): void        │
│ + completeRide(rideId): double   │
│ + cancelRide(rideId): void       │
└──────────────────────────────────┘
        │ uses                    │ uses
        ▼                         ▼
┌─────────────────────────┐   ┌─────────────────────────┐
│  DriverMatchingStrategy │   │    PricingStrategy       │
│     <<interface>>       │   │     <<interface>>        │
├─────────────────────────┤   ├─────────────────────────┤
│ + findDriver(drivers,   │   │ + calculateFare(dist,    │
│   pickup, rideType)     │   │   mins, rideType)        │
└─────────────────────────┘   └─────────────────────────┘
           △                             △
           │                             │
┌──────────────────────┐   ┌─────────────────────────────┐
│ NearestDriverStrategy│   │    SurgePricingStrategy      │
├──────────────────────┤   ├─────────────────────────────┤
│ - MAX_DISTANCE = 5km │   │ - surgeMultiplier: double   │
│ + findDriver(...)    │   │ + calculateFare(...)         │
└──────────────────────┘   └─────────────────────────────┘

┌──────────────────────────┐    ┌──────────────────────────┐
│          Rider            │    │          Driver           │
├──────────────────────────┤    ├──────────────────────────┤
│ - riderId: String        │    │ - driverId: String       │
│ - name: String           │    │ - name: String           │
│ - currentLocation        │    │ - vehicle: Vehicle       │
│ - rating: double         │    │ - currentLocation        │
├──────────────────────────┤    │ - status: DriverStatus   │
│ + updateLocation()       │    │ - rating: double         │
└──────────────────────────┘    ├──────────────────────────┤
                                │ + isAvailable(): boolean │
                                │ + setStatus(status)      │
                                └──────────────────────────┘

┌──────────────────────────────────┐
│              Ride                │
├──────────────────────────────────┤
│ - rideId: String                 │
│ - rider: Rider                   │
│ - driver: Driver                 │
│ - pickup: Location               │
│ - destination: Location          │
│ - rideType: RideType             │
│ - status: RideStatus             │
│ - fare: double                   │
├──────────────────────────────────┤
│ + accept(driver): void           │
│ + start(): void                  │
│ + complete(pricingStrat): void   │
│ + cancel(): void                 │
└──────────────────────────────────┘
```

---

## P7 — Vending Machine

```
┌──────────────────────────────────┐
│          VendingMachine           │
├──────────────────────────────────┤
│ - currentState: VendingMachState │
│ - balance: double                │
│ - selectedProduct: Product       │
│ - inventory: Inventory           │
├──────────────────────────────────┤
│ + insertCoin(amount): void       │
│ + selectProduct(id): void        │
│ + dispenseProduct(): void        │
│ + returnChange(): void           │
│ + setState(state): void          │
│ + addBalance(amount): void       │
│ + resetBalance(): void           │
└──────────────────────────────────┘
        │ delegates to
        ▼
┌──────────────────────────────────┐
│    VendingMachineState           │
│        <<interface>>             │
├──────────────────────────────────┤
│ + insertCoin(machine, amount)    │
│ + selectProduct(machine, id)     │
│ + dispenseProduct(machine)       │
│ + returnChange(machine)          │
└──────────────────────────────────┘
              △
              │ implements
    ┌─────────┼──────────┐
    ▼         ▼          ▼
┌──────────┐ ┌────────────────┐ ┌──────────────────┐
│IdleState │ │ HasMoneyState  │ │ProductSelectedSt │
├──────────┤ ├────────────────┤ ├──────────────────┤
│+insertCoin│ │+insertCoin     │ │+dispenseProduct  │
│+selectProd│ │+selectProduct  │ │+returnChange     │
└──────────┘ └────────────────┘ └──────────────────┘

┌──────────────────────────────────┐
│            Inventory             │
├──────────────────────────────────┤
│ - products: Map<String,Product>  │
│ - stockCount: Map<String,Integer>│
├──────────────────────────────────┤
│ + addProduct(product, qty)       │
│ + isAvailable(id): boolean       │
│ + dispense(id): void             │
│ + getProduct(id): Product        │
└──────────────────────────────────┘
        │ 1 composition *
        ▼
┌──────────────────────────┐
│          Product          │
├──────────────────────────┤
│ - productId: String      │
│ - name: String           │
│ - price: double          │
└──────────────────────────┘
```

---

## P8 — LRU Cache

```
┌──────────────────────────────────┐
│         LRUCache<K,V>            │
├──────────────────────────────────┤
│ - capacity: int                  │
│ - map: Map<K, Node<K,V>>         │
│ - head: Node<K,V>  (dummy MRU)   │
│ - tail: Node<K,V>  (dummy LRU)   │
├──────────────────────────────────┤
│ + get(key): V                    │
│ + put(key, value): void          │
│ - moveToFront(node): void        │
│ - removeNode(node): void         │
│ - insertAtFront(node): void      │
│ + size(): int                    │
└──────────────────────────────────┘
        │ 1 composition N
        ▼
┌──────────────────────────────────┐
│           Node<K,V>              │
├──────────────────────────────────┤
│ + key: K                         │
│ + value: V                       │
│ + prev: Node<K,V>                │
│ + next: Node<K,V>                │
└──────────────────────────────────┘

┌──────────────────────────────────┐
│      ConcurrentLRUCache<K,V>     │
├──────────────────────────────────┤
│ - cache: LRUCache<K,V>           │
│ - lock: ReadWriteLock            │
├──────────────────────────────────┤
│ + get(key): V                    │
│ + put(key, value): void          │
└──────────────────────────────────┘
        │ wraps
        ▼
   LRUCache<K,V>

  Data structure view:
  ┌──────┐   ┌──────┐   ┌──────┐   ┌──────┐   ┌──────┐
  │ HEAD │──►│  D   │──►│  B   │──►│  A   │──►│ TAIL │
  │dummy │◄──│(MRU) │◄──│      │◄──│(LRU) │◄──│dummy │
  └──────┘   └──────┘   └──────┘   └──────┘   └──────┘
              ▲ get(D) moves here         evicted first
```

---

## P9 — Hotel Management

```
┌──────────────────────────────────┐
│        Hotel <<Singleton>>       │
├──────────────────────────────────┤
│ - instance: Hotel                │
│ - name: String                   │
│ - rooms: List<Room>              │
│ - bookings: Map<String,Booking>  │
├──────────────────────────────────┤
│ + getInstance(name, rooms)       │
│ + searchAvailableRooms(type,date)│
│ + bookRoom(guest,roomId,dates)   │
│ + checkIn(bookingId): void       │
│ + checkOut(bookingId): double    │
└──────────────────────────────────┘
    │ 1 composition *   │ 1 composition *
    ▼                   ▼
┌────────────────────┐  ┌──────────────────────────────┐
│        Room         │  │         HotelBooking          │
├────────────────────┤  ├──────────────────────────────┤
│ - roomId: String   │  │ - bookingId: String           │
│ - floor: int       │  │ - guest: Guest                │
│ - type: RoomType   │  │ - room: Room                  │
│ - pricePerNight    │  │ - checkInDate: LocalDate      │
│ - status:RoomStatus│  │ - checkOutDate: LocalDate     │
│ - housekeeping     │  │ - status: BookingStatus       │
├────────────────────┤  ├──────────────────────────────┤
│ + isAvailable()    │  │ + calculateBill(): double     │
│ + reserve()        │  │ + cancel(): void              │
│ + checkIn()        │  └──────────────────────────────┘
│ + checkOut()       │
└────────────────────┘

┌──────────────────────────┐
│          Guest            │
├──────────────────────────┤
│ - guestId: String        │
│ - name: String           │
│ - phone: String          │
│ - idProof: String        │
└──────────────────────────┘

  <<enum>>           <<enum>>             <<enum>>
┌──────────┐    ┌──────────────┐     ┌──────────────────┐
│ RoomType │    │  RoomStatus  │     │HousekeepingStatus│
├──────────┤    ├──────────────┤     ├──────────────────┤
│ STANDARD │    │ AVAILABLE    │     │ CLEAN            │
│ DELUXE   │    │ RESERVED     │     │ DIRTY            │
│ SUITE    │    │ OCCUPIED     │     │ IN_PROGRESS      │
└──────────┘    │ MAINTENANCE  │     └──────────────────┘
                └──────────────┘
```

---

## P10 — Splitwise

```
┌──────────────────────────────────┐
│     ExpenseService <<Singleton>> │
├──────────────────────────────────┤
│ - instance: ExpenseService       │
│ - users: Map<String, User>       │
│ - groups: Map<String, Group>     │
│ - balanceSheet: BalanceSheet     │
├──────────────────────────────────┤
│ + addExpense(groupId, paidBy,    │
│    amount, desc, participants,   │
│    strategy, params): Expense    │
│ + printBalances(): void          │
└──────────────────────────────────┘
        │ uses             │ has-a
        ▼                  ▼
┌─────────────────────┐  ┌──────────────────────────────┐
│   SplitStrategy     │  │        BalanceSheet           │
│   <<interface>>     │  ├──────────────────────────────┤
├─────────────────────┤  │ - balances: Map<userId,       │
│ + calculateSplits() │  │     Map<userId, Double>>      │
│ + validate()        │  ├──────────────────────────────┤
└─────────────────────┘  │ + updateBalance(paidBy,splits)│
           △              │ + getBalance(from,to): double │
           │ implements   │ + printBalances(names)        │
   ┌───────┼────────┐     └──────────────────────────────┘
   ▼       ▼        ▼
┌───────┐ ┌───────┐ ┌────────────┐
│ Equal │ │ Exact │ │ Percentage │
│ Split │ │ Split │ │   Split    │
└───────┘ └───────┘ └────────────┘

┌──────────────────────────┐    ┌──────────────────────────┐
│         Expense           │    │          Group            │
├──────────────────────────┤    ├──────────────────────────┤
│ - expenseId: String      │    │ - groupId: String        │
│ - paidByUserId: String   │    │ - name: String           │
│ - amount: double         │    │ - members: List<User>    │
│ - description: String    │    │ - expenses: List<Expense>│
│ - splits: Map<uid,double>│    ├──────────────────────────┤
│ - createdAt              │    │ + addMember(user)        │
└──────────────────────────┘    │ + addExpense(expense)    │
                                └──────────────────────────┘
```

---

## P11 — KYC Service

```
┌──────────────────────────────────┐
│       KYCService <<Singleton>>   │
├──────────────────────────────────┤
│ - instance: KYCService           │
│ - applications: Map              │
│ - byCustomerId: Map              │
│ - pipeline: VerificationHandler  │
├──────────────────────────────────┤
│ + initiateKYC(customer)          │
│ + submitDocument(appId, doc)     │
│ + triggerVerification(appId)     │
│ + manualReviewDecision(...)      │
└──────────────────────────────────┘
        │ uses
        ▼
┌──────────────────────────────────┐
│   VerificationHandler <<abstract>>│
├──────────────────────────────────┤
│ # next: VerificationHandler      │
├──────────────────────────────────┤
│ + setNext(handler): handler      │
│ + handle(application): boolean   │
└──────────────────────────────────┘
              △
              │ inherits (Chain of Responsibility)
   ┌──────────┼──────────┬──────────┬──────────┐
   ▼          ▼          ▼          ▼          ▼
┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌──────────┐
│DocComp │ │DocExpiry│ │DocAuth │ │RiskScor│ │AutoAppro │
│leteness│ │Handler │ │Handler │ │Handler │ │valHandler│
└────────┘ └────────┘ └────────┘ └────────┘ └──────────┘

┌──────────────────────────────────┐
│          KYCApplication          │
├──────────────────────────────────┤
│ - applicationId: String          │
│ - customer: Customer             │
│ - status: KYCStatus              │
│ - riskLevel: RiskLevel           │
│ - documents: List<Document>      │
│ - auditTrail: List<AuditEntry>   │
├──────────────────────────────────┤
│ + addDocument(doc): void         │
│ + transitionTo(status,by,reason) │
│ + setRiskLevel(risk): void       │
└──────────────────────────────────┘

┌──────────────────────────────────┐
│        KYCPipelineBuilder        │
├──────────────────────────────────┤
│ - handlers: List<Handler>        │
├──────────────────────────────────┤
│ + addDocumentCompletenessCheck() │
│ + addExpiryCheck()               │
│ + addAuthenticityCheck()         │
│ + addRiskScoring(strategy)       │
│ + addAutoApproval()              │
│ + build(): VerificationHandler   │
└──────────────────────────────────┘

┌──────────────────────────────────┐
│       RiskScoringStrategy        │
│         <<interface>>            │
├──────────────────────────────────┤
│ + calculateRisk(app): RiskLevel  │
└──────────────────────────────────┘
           △
┌──────────────────────────────────┐
│     BasicRiskScoringStrategy     │
├──────────────────────────────────┤
│ + calculateRisk(app): RiskLevel  │
└──────────────────────────────────┘
```

---

## P12 — Metering Service

```
┌──────────────────────────────────┐
│    MeteringService <<Singleton>> │
├──────────────────────────────────┤
│ - instance: MeteringService      │
│ - usageRegistry: Map             │
│ - users: Map<String,MeteringUser>│
│ - observers: List<UsageObserver> │
├──────────────────────────────────┤
│ + checkAndRecord(userId,         │
│     feature, meta): UsageResult  │
│ + getUsageStats(userId, feat)    │
│ + resetDailyQuotas(): void       │
│ + addObserver(observer): void    │
└──────────────────────────────────┘
    │ manages              │ notifies
    ▼                      ▼
┌──────────────────┐   ┌──────────────────────────┐
│   MeteringUser    │   │     UsageObserver         │
├──────────────────┤   │      <<interface>>         │
│ - userId: String │   ├──────────────────────────┤
│ - currentPlan    │   │ + onUsageEvent(event)     │
├──────────────────┤   └──────────────────────────┘
│ + upgradePlan()  │              △
└──────────────────┘              │
    │ has-a                ┌──────────────────┐
    ▼                      │ QuotaAlertObserver│
┌──────────────────┐       └──────────────────┘
│       Plan        │
├──────────────────┤
│ - type: PlanType  │
│ - quotaPolicy    │
│ - validUntil     │
├──────────────────┤
│ + isActive(): bool│
└──────────────────┘
    │ has-a
    ▼
┌──────────────────────────────────┐
│         QuotaPolicy              │
│         <<interface>>            │
├──────────────────────────────────┤
│ + getDailyLimit(feature): int    │
│ + isUnlimited(feature): boolean  │
└──────────────────────────────────┘
           △
    ┌──────┴────────┬──────────────┐
    ▼               ▼              ▼
┌──────────┐ ┌──────────┐ ┌──────────────┐
│ FreePlan │ │ Premium  │ │ Enterprise   │
│  Policy  │ │  Policy  │ │   Policy     │
└──────────┘ └──────────┘ └──────────────┘

┌──────────────────────────────────┐
│          FeatureUsage            │
├──────────────────────────────────┤
│ - userId: String                 │
│ - feature: Feature               │
│ - date: LocalDate                │
│ - usedCount: int                 │
│ - dailyLimit: int                │
├──────────────────────────────────┤
│ + canUse(): boolean              │  ← synchronized
│ + increment(): void              │  ← synchronized
│ + getRemainingCount(): int       │
└──────────────────────────────────┘

  key format:  "userId:FEATURE_NAME:2026-04-01"
```

---

## P13 — Job Scheduler

```
┌──────────────────────────────────┐
│      JobScheduler <<Singleton>>  │
├──────────────────────────────────┤
│ - instance: JobScheduler         │
│ - jobQueue: PriorityBlockingQueue│
│ - workerPool: ExecutorService    │
│ - dispatcherThread: Scheduled... │
│ - jobRegistry: Map               │
│ - running: boolean               │
├──────────────────────────────────┤
│ + start(): void                  │
│ + schedule(job,trigger,retry)    │
│ + cancel(jobId): boolean         │
│ + shutdown(): void               │
│ - dispatch(): void               │
│ - executeJob(scheduledJob): void │
└──────────────────────────────────┘
        │ contains
        ▼
┌──────────────────────────────────┐
│          ScheduledJob            │
├──────────────────────────────────┤
│ - job: Job                       │
│ - trigger: Trigger               │
│ - retryPolicy: RetryPolicy       │
│ - status: JobStatus              │
│ - retryCount: int                │
├──────────────────────────────────┤
│ + isReadyToRun(): boolean        │
│ + markRunning(): void            │
│ + markCompleted(): void          │
│ + markFailed(error): void        │
│ + advance(): void                │
│ + compareTo(other): int          │
└──────────────────────────────────┘
    │ has-a      │ has-a        │ has-a
    ▼            ▼              ▼
┌─────────┐ ┌──────────────┐ ┌──────────────────┐
│  Job    │ │   Trigger    │ │   RetryPolicy    │
│<<iface>>│ │  <<iface>>   │ ├──────────────────┤
├─────────┤ ├──────────────┤ │ - maxRetries: int│
│+execute()│ │+getNextFire()│ │ - delaySeconds   │
│+getPrior │ │+hasNextFire()│ │ - exponential    │
└─────────┘ └──────────────┘ ├──────────────────┤
    △               △         │+getDelayForAttempt│
    │               │         └──────────────────┘
 ┌──────┐    ┌──────┴──────┬────────────┐
 │ Base │    ▼             ▼            ▼
 │ Job  │ ┌────────┐ ┌──────────┐ ┌────────┐
 └──────┘ │OneShot │ │FixedRate │ │  Cron  │
    △     │Trigger │ │ Trigger  │ │Trigger │
    │     └────────┘ └──────────┘ └────────┘
┌──────────────────┐
│ReportGeneration  │
│      Job         │
└──────────────────┘
```

---

## P14 — API Rate Limiter

```
┌──────────────────────────────────┐
│   RateLimiterService <<Singleton>>│
├──────────────────────────────────┤
│ - instance: RateLimiterService   │
│ - endpointRules: Map<String,Rule>│
│ - defaultAlgorithm               │
│ - defaultRule: RateLimitRule     │
├──────────────────────────────────┤
│ + checkLimit(clientKey,endpoint) │
│ + addEndpointRule(endpoint, rule)│
└──────────────────────────────────┘
        │ uses             │ uses
        ▼                  ▼
┌────────────────────┐  ┌────────────────────────┐
│   RateLimitRule    │  │   RateLimitAlgorithm   │
├────────────────────┤  │      <<interface>>      │
│ - ruleId: String   │  ├────────────────────────┤
│ - maxRequests: int │  │ + isAllowed(clientKey,  │
│ - windowSeconds    │  │     rule): Result       │
│ - refillRate       │  └────────────────────────┘
└────────────────────┘            △
                                   │ implements
                       ┌───────────┼───────────────┐
                       ▼           ▼               ▼
               ┌────────────┐ ┌──────────────┐ ┌─────────────┐
               │FixedWindow │ │SlidingWindow │ │ TokenBucket │
               │ Algorithm  │ │Log Algorithm │ │  Algorithm  │
               └────────────┘ └──────────────┘ └─────────────┘
                                                      │ contains
                                                      ▼
                                               ┌──────────────┐
                                               │ TokenBucket  │
                                               │ (inner class)│
                                               ├──────────────┤
                                               │ - capacity   │
                                               │ - tokens     │
                                               │ - refillRate │
                                               │ - lastRefill │
                                               ├──────────────┤
                                               │ + consume()  │
                                               │ - refill()   │
                                               └──────────────┘

┌──────────────────────────────────┐
│         RateLimitResult          │
├──────────────────────────────────┤
│ - allowed: boolean               │
│ - remainingTokens: int           │
│ - retryAfterSeconds: long        │
│ - reason: String                 │
├──────────────────────────────────┤
│ + allowed(remaining) <<static>>  │
│ + denied(retry,reason) <<static>>│
└──────────────────────────────────┘
```

---

## P15 — Notification Service

```
┌──────────────────────────────────┐
│  NotificationService <<Singleton>>│
├──────────────────────────────────┤
│ - instance: NotificationService  │
│ - channelHandlers: Map<Ch,Handler>│
│ - routingStrategy                │
│ - userPreferences: Map           │
│ - userContacts: Map              │
│ - asyncExecutor: ExecutorService │
├──────────────────────────────────┤
│ + send(notification): void       │
│ + setUserPreference(pref)        │
│ + setUserContactInfo(info)       │
│ + registerHandler(handler)       │
└──────────────────────────────────┘
    │ uses                 │ uses
    ▼                      ▼
┌──────────────────┐   ┌──────────────────────────┐
│  ChannelHandler  │   │     RoutingStrategy       │
│  <<interface>>   │   │      <<interface>>         │
├──────────────────┤   ├──────────────────────────┤
│ + getChannel()   │   │ + determineChannels(      │
│ + send(notif,    │   │     priority, userPref)   │
│     address)     │   └──────────────────────────┘
└──────────────────┘              △
        △                         │
   ┌────┼────┬────┐    ┌──────────────────────────┐
   ▼    ▼    ▼    ▼    │ PriorityBasedRoutingStrat │
┌──┐ ┌──┐ ┌──┐ ┌────┐  └──────────────────────────┘
│Em│ │SM│ │Pu│ │Slack│
│ail│ │S │ │sh│ │    │
└──┘ └──┘ └──┘ └────┘

┌──────────────────────────────────┐
│         Notification             │
├──────────────────────────────────┤
│ - notificationId: String         │
│ - recipientId: String            │
│ - subject: String                │
│ - body: String                   │
│ - priority: NotificationPriority │
│ - metadata: Map<String,String>   │
└──────────────────────────────────┘

┌──────────────────────────────────┐
│     UserNotificationPreference   │
├──────────────────────────────────┤
│ - userId: String                 │
│ - enabledChannels: Set<Channel>  │
│ - doNotDisturb: boolean          │
│ - dndStart: LocalTime            │
│ - dndEnd: LocalTime              │
├──────────────────────────────────┤
│ + isChannelEnabled(channel)      │
│ + isDNDActive(): boolean         │
└──────────────────────────────────┘
```

---

## P16 — Chess Game

```
┌──────────────────────────────────┐
│           ChessGame              │
├──────────────────────────────────┤
│ - board: Board                   │
│ - whitePlayer: ChessPlayer       │
│ - blackPlayer: ChessPlayer       │
│ - currentTurn: Color             │
│ - status: GameStatus             │
│ - moveHistory: List<Move>        │
├──────────────────────────────────┤
│ + makeMove(from, to): Move       │
│ + getLegalMoves(pos): List       │
│ - isInCheck(color): boolean      │
│ - isCheckmate(color): boolean    │
└──────────────────────────────────┘
    │ has-a                │ contains
    ▼                      ▼
┌──────────────────┐   ┌──────────────────────────┐
│      Board        │   │           Move            │
├──────────────────┤   ├──────────────────────────┤
│ - grid:Piece[][] │   │ - from: Position         │
├──────────────────┤   │ - to: Position           │
│ + getPiece(pos)  │   │ - piece: Piece           │
│ + setPiece(pos,p)│   │ - capturedPiece: Piece   │
│ + findKing(color)│   └──────────────────────────┘
│ + isUnderAttack()│
└──────────────────┘
    │ 1 contains *
    ▼
┌──────────────────────────────────┐
│         Piece <<abstract>>       │
├──────────────────────────────────┤
│ # color: Color                   │
│ # type: PieceType                │
│ # hasMoved: boolean              │
├──────────────────────────────────┤
│ + getPossibleMoves(pos,board)    │  ← overridden by each piece
│ + getSymbol(): String            │
│ + markMoved(): void              │
│ # isValidDestination(pos,board)  │
└──────────────────────────────────┘
              △
              │ inherits
   ┌──────────┼────────┬──────────┬──────────┬──────────┐
   ▼          ▼        ▼          ▼          ▼          ▼
┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌────────┐ ┌──────┐
│ King │ │Queen │ │ Rook │ │Bishop│ │ Knight │ │ Pawn │
└──────┘ └──────┘ └──────┘ └──────┘ └────────┘ └──────┘
           │ delegates
           │ ────────────► Rook  (for straight moves)
           └ ────────────► Bishop (for diagonal moves)

┌──────────────────────┐
│      ChessPlayer      │
├──────────────────────┤
│ - playerId: String   │
│ - name: String       │
│ - color: Color       │
└──────────────────────┘
```

---

## P17 — ATM Machine

```
┌──────────────────────────────────┐
│              ATM                 │
├──────────────────────────────────┤
│ - atmId: String                  │
│ - bankService: BankService       │
│ - cashAvailable: double          │
│ - currentState: ATMState         │
│ - currentCard: Card              │
│ - currentTransaction: TxnType   │
├──────────────────────────────────┤
│ + insertCard(card): void         │
│ + enterPin(pin): void            │
│ + withdraw(amount): void         │
│ + deposit(amount): void          │
│ + checkBalance(): void           │
│ + cancel(): void                 │
│ + ejectCard(): void              │
│ + dispenseCash(amount): void     │
└──────────────────────────────────┘
        │ delegates to
        ▼
┌──────────────────────────────────┐
│         ATMState <<interface>>   │
├──────────────────────────────────┤
│ + insertCard(atm, card)          │
│ + enterPin(atm, pin)             │
│ + selectTransaction(atm, type)   │
│ + withdraw(atm, amount)          │
│ + deposit(atm, amount)           │
│ + checkBalance(atm)              │
│ + cancel(atm)                    │
└──────────────────────────────────┘
              △
              │ implements
    ┌─────────┼──────────┬──────────────────────┐
    ▼         ▼          ▼                       ▼
┌──────────┐ ┌────────────────┐ ┌─────────────┐ ┌──────────────────┐
│ IdleATM  │ │CardInsertedATM │ │PinVerified  │ │TxnInProgressATM  │
│  State   │ │    State       │ │  ATMState   │ │     State        │
└──────────┘ └────────────────┘ └─────────────┘ └──────────────────┘

┌──────────────────────────┐    ┌──────────────────────────┐
│           Card            │    │        BankService        │
├──────────────────────────┤    ├──────────────────────────┤
│ - cardNumber: String     │    │ - accounts: Map           │
│ - accountId: String      │    ├──────────────────────────┤
│ - pin: String            │    │ + withdraw(id, amount)   │
│ - expiryDate: LocalDate  │    │ + deposit(id, amount)    │
│ - failedPinAttempts: int │    │ + getBalance(id): double │
│ - blocked: boolean       │    └──────────────────────────┘
├──────────────────────────┤              │ manages
│ + verifyPin(pin): boolean│              ▼
│ + isValid(): boolean     │    ┌──────────────────────────┐
│ + isBlocked(): boolean   │    │        BankAccount        │
└──────────────────────────┘    ├──────────────────────────┤
                                │ - accountId: String      │
                                │ - balance: double        │
                                │ - blocked: boolean       │
                                ├──────────────────────────┤
                                │ + debit(amount): boolean │
                                │ + credit(amount): void   │
                                └──────────────────────────┘
```

---

## P18 — E-commerce Order Management

```
┌──────────────────────────────────┐
│      OrderService <<Singleton>>  │
├──────────────────────────────────┤
│ - instance: OrderService         │
│ - inventoryService               │
│ - orders: Map<String, Order>     │
├──────────────────────────────────┤
│ + placeOrder(cart): Order        │
│ + confirmPayment(orderId)        │
│ + shipOrder(orderId, trackingId) │
│ + deliverOrder(orderId)          │
│ + cancelOrder(orderId)           │
└──────────────────────────────────┘
        │ uses
        ▼
┌──────────────────────────────────┐
│         InventoryService         │
├──────────────────────────────────┤
│ - stock: Map<String, Integer>    │
├──────────────────────────────────┤
│ + addStock(productId, qty)       │
│ + reserveStock(items): boolean   │  ← synchronized (all-or-nothing)
│ + releaseStock(items): void      │
│ + getStock(productId): int       │
└──────────────────────────────────┘

┌──────────────────────────────────┐
│              Cart                │
├──────────────────────────────────┤
│ - cartId: String                 │
│ - customerId: String             │
│ - items: Map<String, CartItem>   │
├──────────────────────────────────┤
│ + addItem(product, qty)          │
│ + removeItem(productId)          │
│ + getTotalAmount(): double       │
│ + isEmpty(): boolean             │
└──────────────────────────────────┘
        │ 1 contains *
        ▼
┌──────────────────────┐    ┌──────────────────────┐
│       CartItem        │    │       Product         │
├──────────────────────┤    ├──────────────────────┤
│ - product: Product   │───►│ - productId: String  │
│ - quantity: int      │    │ - name: String       │
├──────────────────────┤    │ - basePrice: double  │
│ + getSubtotal()      │    └──────────────────────┘
└──────────────────────┘

┌──────────────────────────────────┐
│              Order               │
├──────────────────────────────────┤
│ - orderId: String                │
│ - customerId: String             │
│ - items: List<OrderItem>         │
│ - totalAmount: double            │
│ - status: OrderStatus            │
│ - trackingId: String             │
├──────────────────────────────────┤
│ + transitionStatus(newStatus)    │
│ + assignTracking(trackingId)     │
└──────────────────────────────────┘
        │ 1 contains *
        ▼
┌──────────────────────────────────┐
│            OrderItem             │
├──────────────────────────────────┤
│ - productId: String              │
│ - productName: String            │
│ - priceAtOrderTime: double       │  ← price snapshot, not live ref
│ - quantity: int                  │
├──────────────────────────────────┤
│ + getSubtotal(): double          │
└──────────────────────────────────┘

  <<enum>> OrderStatus
  PENDING_PAYMENT → PAYMENT_CONFIRMED → PROCESSING → SHIPPED → DELIVERED
                                             └──────────────────────────► CANCELLED
```

---

## P19 — Log Aggregation & Monitoring

```
┌──────────────────────────────────┐
│    LogAggregator <<Singleton>>   │
├──────────────────────────────────┤
│ - instance: LogAggregator        │
│ - routes: List<LogRoute>         │
│ - buffer: BlockingQueue<LogEntry>│
│ - processor: ExecutorService     │
├──────────────────────────────────┤
│ + ingest(entry): void            │
│ + addRoute(route): void          │
│ - startProcessing(): void        │
│ + shutdown(): void               │
└──────────────────────────────────┘
        │ 1 contains *
        ▼
┌──────────────────────────────────┐
│            LogRoute              │
├──────────────────────────────────┤
│ - filters: List<LogFilter>       │
│ - sink: LogSink                  │
├──────────────────────────────────┤
│ + process(entry): void           │
└──────────────────────────────────┘
    │ has *           │ has 1
    ▼                 ▼
┌──────────────────┐ ┌──────────────────────────┐
│    LogFilter     │ │        LogSink            │
│  <<interface>>   │ │      <<interface>>         │
├──────────────────┤ ├──────────────────────────┤
│ + accept(entry)  │ │ + write(entry): void      │
└──────────────────┘ │ + getSinkName(): String   │
        △            └──────────────────────────┘
        │ implements            △
   ┌────┴────────┐              │ implements
   ▼             ▼         ┌────┴──────┬──────────────┐
┌──────────┐ ┌─────────┐   ▼          ▼              ▼
│  Level   │ │ Service │ ┌─────────┐ ┌──────────┐ ┌──────────┐
│  Filter  │ │ Filter  │ │ Console │ │  File    │ │ Alerting │
└──────────┘ └─────────┘ │ Sink   │ │  Sink    │ │  Sink    │
                          └─────────┘ └──────────┘ └──────────┘
                                                        │ has *
                                                        ▼
                                               ┌──────────────────┐
                                               │    AlertRule     │
                                               ├──────────────────┤
                                               │ - ruleName       │
                                               │ - triggerLevel   │
                                               │ - messagePattern │
                                               │ - alertChannel   │
                                               ├──────────────────┤
                                               │ + matches(entry) │
                                               │ + trigger(entry) │
                                               └──────────────────┘

┌──────────────────────────┐    ┌──────────────────────────┐
│         LogEntry          │    │          Logger           │
├──────────────────────────┤    ├──────────────────────────┤
│ - logId: String          │    │ - serviceName: String    │
│ - serviceName: String    │    │ - aggregator: LogAgg..   │
│ - level: LogLevel        │    ├──────────────────────────┤
│ - message: String        │    │ + info(message)          │
│ - timestamp              │    │ + warn(message)          │
│ - context: Map           │    │ + error(msg, throwable)  │
│ - throwable: Throwable   │    │ + fatal(msg, throwable)  │
└──────────────────────────┘    └──────────────────────────┘
```

---

## P20 — Distributed Cache with Invalidation

```
┌──────────────────────────────────┐
│           CacheManager<V>        │
├──────────────────────────────────┤
│ - maxSize: int                   │
│ - store: Map<String,CacheEntry>  │
│ - evictionPolicy: EvictionPolicy │
│ - writePolicy: WritePolicyType   │
│ - dataSource: DataSource<V>      │
│ - listeners: List<Listener>      │
│ - ttlCleanupExecutor             │
│ - hits: long                     │
│ - misses: long                   │
├──────────────────────────────────┤
│ + get(key): Optional<V>          │
│ + put(key, value, ttlMs): void   │
│ + invalidate(key, reason): void  │
│ + invalidatePattern(prefix)      │
│ + getStats(): CacheStats         │
│ + shutdown(): void               │
└──────────────────────────────────┘
    │ contains *          │ uses
    ▼                     ▼
┌──────────────────┐   ┌──────────────────────────┐
│  CacheEntry<V>   │   │      EvictionPolicy<V>   │
├──────────────────┤   │       <<interface>>        │
│ - key: String    │   ├──────────────────────────┤
│ - value: V       │   │ + selectEvictionKey(map) │
│ - accessCount    │   └──────────────────────────┘
│ - lastAccessTime │              △
│ - createdAt      │              │ implements
│ - ttlMillis      │    ┌─────────┼──────────┐
├──────────────────┤    ▼         ▼          ▼
│ + isExpired()    │ ┌──────┐ ┌──────┐ ┌──────┐
│ + recordAccess() │ │ LRU  │ │ LFU  │ │ TTL  │
│ + setValue(v)    │ │Policy│ │Policy│ │Policy│
└──────────────────┘ └──────┘ └──────┘ └──────┘

┌──────────────────────────────────┐
│   CacheInvalidationListener      │
│         <<interface>>            │
├──────────────────────────────────┤
│ + onInvalidation(event): void    │
└──────────────────────────────────┘

┌──────────────────────────────────┐
│       DataSource<V>              │
│        <<interface>>             │
├──────────────────────────────────┤
│ + load(key): V                   │
│ + save(key, value): void         │
│ + delete(key): void              │
└──────────────────────────────────┘

  <<enum>> WritePolicyType
  ┌──────────────────────────────────┐
  │ WRITE_THROUGH  - write to DB immediately on put  │
  │ WRITE_BEHIND   - write to DB async after put     │
  │ CACHE_ASIDE    - app loads from DB on miss       │
  └──────────────────────────────────┘

┌──────────────────────────────────┐
│           CacheStats             │
├──────────────────────────────────┤
│ - hits: long                     │
│ - misses: long                   │
│ - hitRate: double                │
│ - currentSize: int               │
└──────────────────────────────────┘
```

---

## Relationship Symbols Reference

```
  A ──────────► B     A has a reference to B  (association)
  A ──────────◆ B     A owns B; B dies if A dies  (composition)
  A ──────────◇ B     A references B; B lives independently  (aggregation)
  A ──────────▷ B     A extends B  (inheritance / is-a)
  A - - - - -▷ B     A implements B  (interface realization)

  - field              private field
  + method()           public method
  # field              protected field
  <<Singleton>>        only one instance exists
  <<abstract>>         cannot be instantiated directly
  <<interface>>        defines a contract, no implementation
  <<enum>>             enumeration of fixed values
  <<static>>           belongs to the class, not an instance
```

---

*End of Class Diagrams Appendix — 20 problems, paste after your existing guide.*
*End of Sequence Diagrams Appendix — 20 problems, full flows, paste after your existing guide.*

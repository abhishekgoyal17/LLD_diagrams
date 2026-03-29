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

*End of Sequence Diagrams Appendix — 20 problems, full flows, paste after your existing guide.*

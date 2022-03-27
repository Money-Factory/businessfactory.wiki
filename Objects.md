```ts
interface BigNum {
    // Use the built in big-number type
}

interface Game {
    Player: Player;
    CalcBusiness: (Player) => BigInt;
}

interface Player {
    Dollars: BigNum; // Primary Exchange Currency
    Business: BigNum; // Primary Currency, dollars per second
    Prestige: BigNum; // Prestige
    Teams: Team[]; // Generators
    OfficeUpgrades: Upgrade[]; // Upgrade which applies to the manual tapping
}

enum Employee {
    Accountant,
    FactoryWorker,
    CEO
}

enum UpgradeType {
    Additive,
    Multiplicative
}

enum PurchaseState {
    Available,
    Locked,
    Purchased
}

interface Upgrade {
    PurchaseState: PurchaseState
    BaseValue: number // Base value of this upgrade
    Upgrades: Upgrade[] // Upgrades to this upgrade
    Type: UpgradeType // To add or Multiple in Effect function
    CalcMetaUpgrades: () => number; // Calculated from BaseValue and Upgrades
    CalcProduction: (number) => number; // number (+ or *) CalcMetaUpgrades()
}

interface Team {
    Type: Employee;
    Size: number;
    BaseProduction: number; // constant
    GrowthRate: number; // constant
    Upgrades: Upgrade[]; // Constant array Multipliers
    CalcProduction: () => number; // Calculated from BaseProduction, GrowthRate, and Upgrades[i].CalcProduction()  
    CalcCost: (number) => number; // calc cost for the nth team member
}
```
module 0x2aa28a4e4df50c71ae00ef28c512e69c1274aed1fb5063164bb7f5405b5337c4::calculator {

    use std::vector;
    use std::signer;
    use std::timestamp;

    // Each calculation record
    struct CalculationRecord has copy, drop, store {
        operand1: u64,
        operand2: u64,
        operation: u8, // 1=add, 2=sub, 3=mul, 4=div
        result: u64,
        timestamp: u64,
    }

    // History for each user
    struct CalculatorHistory has key {
        calculations: vector<CalculationRecord>
    }

    // Initialize user history
    public entry fun init_user(account: &signer) {
        let addr = signer::address_of(account);
        move_to(account, CalculatorHistory { calculations: vector::empty<CalculationRecord>() });
    }

    // Internal helper to record a calculation
    fun record(addr: address, op: u8, a: u64, b: u64, result: u64) {
        let history_ref = borrow_global_mut<CalculatorHistory>(addr);
        let record = CalculationRecord {
            operand1: a,
            operand2: b,
            operation: op,
            result,
            timestamp: timestamp::now_seconds(),
        };
        vector::push_back(&mut history_ref.calculations, record);
    }

    // Entry functions (on-chain transactions)
    public entry fun add(account: &signer, a: u64, b: u64) {
        let result = a + b;
        record(signer::address_of(account), 1, a, b, result);
    }

    public entry fun subtract(account: &signer, a: u64, b: u64) {
        let result = a - b;
        record(signer::address_of(account), 2, a, b, result);
    }

    public entry fun multiply(account: &signer, a: u64, b: u64) {
        let result = a * b;
        record(signer::address_of(account), 3, a, b, result);
    }

    public entry fun divide(account: &signer, a: u64, b: u64) {
        assert!(b != 0, 1);
        let result = a / b;
        record(signer::address_of(account), 4, a, b, result);
    }

    // View (read-only) functions
    public fun compute_add(a: u64, b: u64): u64 { a + b }
    public fun compute_subtract(a: u64, b: u64): u64 { a - b }
    public fun compute_multiply(a: u64, b: u64): u64 { a * b }
    public fun compute_divide(a: u64, b: u64): u64 {
        assert!(b != 0, 1);
        a / b
    }

    public fun get_history_length(addr: address): u64 {
        if (exists<CalculatorHistory>(addr)) {
            let h = borrow_global<CalculatorHistory>(addr);
            vector::length(&h.calculations)
        } else {
            0
        }
    }
}

# 🕵️‍♂️✨ My First ZK Circuit (Noir)

A tiny beginner-friendly **Noir zk circuit** that proves two values are **not equal** ✅  
(Without revealing the private one 🔒)

---

## 🧩 Circuit

```rust
fn main(x: Field, y: pub Field) {
    assert(x != y);
}

#[test]
fn test_main() {
    main(1, 2);

    // Uncomment to make test fail
    // main(1, 1);
}
```

### 🔍 What’s happening here?

* 🔒 `x` is a **private input**
* 🌍 `y` is a **public input**
* 🧾 The prover generates a proof that **x != y**
* 🕶️ …without revealing `x`

---

## 🛠️ Requirements

Make sure you have these installed:

* 🖤 **Noir**
* ⚙️ **nargo**
* 🧱 **bb** (Barretenberg backend)

---

## 🚀 Build + Execute

### 1️⃣ Compile the circuit

```sh
nargo compile
```

### 2️⃣ Generate witness

```sh
nargo execute
```

✅ This creates:

* 📄 `target/my_first_zk_noir_project.json` *(compiled circuit)*
* 🧾 `target/my_first_zk_noir_project.gz` *(witness)*

---

## 🧪 Prove

If you try proving **without a verification key**, you may see:

```txt
Unable to open file: ./target/vk
```

### ✅ Fix: generate proof AND write the vk

```sh
bb prove -b ./target/my_first_zk_noir_project.json \
  -w ./target/my_first_zk_noir_project.gz \
  --write_vk \
  -o ./target
```

✅ This produces:

* 🧾 `target/proof`
* 🔑 `target/vk`
* 🌍 `target/public_inputs`

---

## ✅ Verify

### ✅ Correct verification command

```sh
bb verify -k ./target/vk -p ./target/proof -i ./target/public_inputs
```

Expected output 🎉:

```txt
Proof verified successfully
```

⚠️ **Note:**
Using this is ❌ incorrect:

```sh
bb verify -p ./target/vk
```

Because it treats **vk like a proof** 🤦‍♂️

---

## 📚 What I Learned

* 🧠 How Noir circuits enforce constraints using `assert`
* 🧾 How to generate a witness (`nargo execute`)
* 🔐 How to prove/verify with `bb` using:

  * 🔑 verification key (`vk`)
  * 🌍 public inputs
  * 🧾 proof file

---

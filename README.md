# ZKProof generation workflow
```bash
@dhruv-proton ➜ /workspaces/fantastic-eureka/my_first_zk_noir_project (main) $ nargo execute
[my_first_zk_noir_project] Circuit witness successfully solved
[my_first_zk_noir_project] Witness saved to target/my_first_zk_noir_project.gz
@dhruv-proton ➜ /workspaces/fantastic-eureka/my_first_zk_noir_project (main) $ nargo compile
@dhruv-proton ➜ /workspaces/fantastic-eureka/my_first_zk_noir_project (main) $ bb prove -b 
./target/my_first_zk_noir_project.json -w ./target/my_first_zk_noir_project.gz -o ./target
Scheme is: ultra_honk, num threads: 2 (mem: 9.37 MiB)
Unable to open file: ./target/vk
@dhruv-proton ➜ /workspaces/fantastic-eureka/my_first_zk_noir_project (main) $ bb prove -b ./target/my_first_zk_noir_project.json -w ./target/my_first_zk_noir_project.gz -o ./target
Scheme is: ultra_honk, num threads: 2 (mem: 9.39 MiB)
Unable to open file: ./target/vk
@dhruv-proton ➜ /workspaces/fantastic-eureka/my_first_zk_noir_project (main) $ bb prove -b ./target/my_first_zk_noir_project.json -w ./target/my_first_zk_noir_project.gz --write_vk  
-o ./target
Scheme is: ultra_honk, num threads: 2 (mem: 9.39 MiB)
CircuitProve: Proving key computed in 194 ms (mem: 13.37 MiB)
WARNING: computing verification key while proving. Pass in a precomputed vk for better performance. (mem: 13.37 MiB)
Public inputs saved to "./target/public_inputs" (mem: 16.99 MiB)
Proof saved to "./target/proof" (mem: 16.99 MiB)
VK saved to "./target/vk" (mem: 16.99 MiB)
VK Hash saved to "./target/vk_hash" (mem: 16.99 MiB)
@dhruv-proton ➜ /workspaces/fantastic-eureka/my_first_zk_noir_project (main) $ bb verify -p ./target/vk
Scheme is: ultra_honk, num threads: 2 (mem: 9.39 MiB)
Assertion failed: (uint256_t(fr_vec[1]) < (uint256_t(1) << (TOTAL_BITS - NUM_LIMB_BITS * 2)))
  Left   : 0x0000000000000000000000000000006a487f2289768ce23203d7a034664b63c7
  Right  : 0x0000000000000000000000000000000000400000000000000000000000000000
  Reason : Conversion error here usually implies some bad proof serde or parsing
@dhruv-proton ➜ /workspaces/fantastic-eureka/my_first_zk_noir_project (main) $ bb verify -k ./target/vk -p ./target/proof -i ./target/public_inputs
Scheme is: ultra_honk, num threads: 2 (mem: 9.41 MiB)
Proof verified successfully (mem: 12.12 MiB)

```
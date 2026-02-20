# contract42.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

// Web3 counter smart contract
contract Contract42 {
    uint public total;

    function add(uint x) public {
        total += x;
    }
}

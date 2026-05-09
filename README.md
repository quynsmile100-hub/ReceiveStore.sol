# ReceiveStore.sol
ReceiveStore.sol
pragma solidity ^0.8.20;
contract ReceiveStore {
    uint public total;

    receive() external payable {
        total += msg.value;
    }
}

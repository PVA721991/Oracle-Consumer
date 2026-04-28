# Oracle-Consumer
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

contract PriceOracleConsumer {
    uint256 public latestPrice;
    uint256 public lastUpdated;

    event PriceUpdated(uint256 newPrice);

    function updatePrice(uint256 _price) public {
        latestPrice = _price;
        lastUpdated = block.timestamp;
        emit PriceUpdated(_price);
    }

    function getLatestPrice() public view returns (uint256, uint256) {
        return (latestPrice, lastUpdated);
    }
}

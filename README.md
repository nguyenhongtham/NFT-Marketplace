# NFT-Marketplace
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/IERC721.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract BaseMarketplace is Ownable {
    struct Listing {
        address seller;
        uint256 price;
        bool active;
    }

    mapping(uint256 => Listing) public listings;
    IERC721 public nftContract;

    event Listed(uint256 tokenId, uint256 price);
    event Sold(uint256 tokenId, address buyer, uint256 price);

    constructor(address _nftContract) Ownable(msg.sender) {
        nftContract = IERC721(_nftContract);
    }

    function listItem(uint256 tokenId, uint256 price) public {
        require(nftContract.ownerOf(tokenId) == msg.sender, "Not owner");
        listings[tokenId] = Listing(msg.sender, price, true);
        nftContract.transferFrom(msg.sender, address(this), tokenId);
        emit Listed(tokenId, price);
    }

    function buyItem(uint256 tokenId) public payable {
        Listing memory item = listings[tokenId];
        require(item.active, "Not listed");
        require(msg.value >= item.price, "Insufficient payment");

        nftContract.transferFrom(address(this), msg.sender, tokenId);
        payable(item.seller).transfer(item.price);

        listings[tokenId].active = false;
        emit Sold(tokenId, msg.sender, item.price);
    }
}

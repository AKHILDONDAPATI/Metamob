// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

/**
 * @title MetaMob
 * @dev A decentralized social platform smart contract
 * @author MetaMob Team
 */
contract Project {
    
    // State variables
    address public owner;
    uint256 public totalUsers;
    uint256 public totalPosts;
    
    // Structs
    struct User {
        address userAddress;
        string username;
        string bio;
        uint256 reputation;
        uint256 joinedAt;
        bool isActive;
    }
    
    struct Post {
        uint256 id;
        address author;
        string content;
        uint256 timestamp;
        uint256 likes;
        bool isActive;
    }
    
    // Mappings
    mapping(address => User) public users;
    mapping(uint256 => Post) public posts;
    mapping(address => bool) public registeredUsers;
    mapping(uint256 => mapping(address => bool)) public postLikes;
    
    // Events
    event UserRegistered(address indexed user, string username);
    event PostCreated(uint256 indexed postId, address indexed author, string content);
    event PostLiked(uint256 indexed postId, address indexed liker);
    
    // Modifiers
    modifier onlyOwner() {
        require(msg.sender == owner, "Only owner can call this function");
        _;
    }
    
    modifier onlyRegistered() {
        require(registeredUsers[msg.sender], "User must be registered");
        _;
    }
    
    modifier validPost(uint256 _postId) {
        require(_postId > 0 && _postId <= totalPosts, "Invalid post ID");
        require(posts[_postId].isActive, "Post is not active");
        _;
    }
    
    /**
     * @dev Constructor sets the contract owner
     */
    constructor() {
        owner = msg.sender;
        totalUsers = 0;
        totalPosts = 0;
    }
    
    /**
     * @dev Core Function 1: Register a new user to the platform
     * @param _username The username for the new user
     * @param _bio A short biography of the user
     */
    function registerUser(string memory _username, string memory _bio) external {
        require(!registeredUsers[msg.sender], "User already registered");
        require(bytes(_username).length > 0, "Username cannot be empty");
        require(bytes(_username).length <= 50, "Username too long");
        require(bytes(_bio).length <= 200, "Bio too long");
        
        users[msg.sender] = User({
            userAddress: msg.sender,
            username: _username,
            bio: _bio,
            reputation: 0,
            joinedAt: block.timestamp,
            isActive: true
        });
        
        registeredUsers[msg.sender] = true;
        totalUsers++;
        
        emit UserRegistered(msg.sender, _username);
    }
    
    /**
     * @dev Core Function 2: Create a new post on the platform
     * @param _content The content of the post
     */
    function createPost(string memory _content) external onlyRegistered {
        require(bytes(_content).length > 0, "Post content cannot be empty");
        require(bytes(_content).length <= 500, "Post content too long");
        
        totalPosts++;
        
        posts[totalPosts] = Post({
            id: totalPosts,
            author: msg.sender,
            content: _content,
            timestamp: block.timestamp,
            likes: 0,
            isActive: true
        });
        
        // Increase author's reputation
        users[msg.sender].reputation += 1;
        
        emit PostCreated(totalPosts, msg.sender, _content);
    }
    
    /**
     * @dev Core Function 3: Like a post on the platform
     * @param _postId The ID of the post to like
     */
    function likePost(uint256 _postId) external onlyRegistered validPost(_postId) {
        require(!postLikes[_postId][msg.sender], "User already liked this post");
        require(posts[_postId].author != msg.sender, "Cannot like your own post");
        
        postLikes[_postId][msg.sender] = true;
        posts[_postId].likes++;
        
        // Increase post author's reputation
        users[posts[_postId].author].reputation += 2;
        
        emit PostLiked(_postId, msg.sender);
    }
    
    // View functions
    function getUserInfo(address _user) external view returns (User memory) {
        require(registeredUsers[_user], "User not registered");
        return users[_user];
    }
    
    function getPost(uint256 _postId) external view validPost(_postId) returns (Post memory) {
        return posts[_postId];
    }
    
    function hasUserLikedPost(uint256 _postId, address _user) external view returns (bool) {
        return postLikes[_postId][_user];
    }
    
    // Owner functions
    function deactivatePost(uint256 _postId) external onlyOwner validPost(_postId) {
        posts[_postId].isActive = false;
    }
    
    function getTotalStats() external view returns (uint256, uint256) {
        return (totalUsers, totalPosts);
    }
}

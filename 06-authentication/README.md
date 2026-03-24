# Authentication & Protected Routes

## Overview
This phase adds authentication to the existing APIs you built in previous phases. You'll enhance your file-based APIs with JWT authentication, protected routes, and user management. This demonstrates the progressive enhancement approach - taking working APIs and making them more secure and feature-rich.

## Learning Objectives
- Implement JWT authentication
- Add user registration and login
- Protect existing API routes
- Enhance APIs with user context
- Learn authentication best practices

## Prerequisites
- Completed phases 01-05
- Working file-based APIs
- Database schema designed

## Progressive Enhancement Philosophy

We'll enhance the existing APIs step by step:
1. **Current**: `GET /api/rooms` (returns all rooms)
2. **Enhanced**: `GET /api/rooms` (returns user's accessible rooms)
3. **Further**: Add room permissions and user roles

## Phase Steps

### Step 1: User Service Enhancement
**Duration**: 1 hour

#### What You'll Learn
- Password hashing with bcrypt
- User data validation
- Authentication vs authorization

#### Implementation

**Navigate to chat service repository and install additional dependencies:**
```bash
cd chat-service
npm install bcryptjs jsonwebtoken express-validator
```

**Enhance user service (`src/services/userService.js`):**
```javascript
const fileStorage = require('./fileStorage');
const bcrypt = require('bcryptjs');

class UserService {
  async getAllUsers() {
    const users = await fileStorage.getAll('users');
    // Return users without password hashes for security
    return users.map(user => this.sanitizeUser(user));
  }

  async getUserById(id) {
    const users = await fileStorage.getAll('users');
    const user = users.find(u => u.id === id);
    
    if (!user) {
      throw new Error('User not found');
    }

    return this.sanitizeUser(user);
  }

  async getUserByEmail(email) {
    const users = await fileStorage.getAll('users');
    return users.find(u => u.email === email);
  }

  async createUser(userData) {
    const users = await fileStorage.getAll('users');
    
    // Check if user already exists
    const existingUser = users.find(u => 
      u.email === userData.email || u.username === userData.username
    );
    
    if (existingUser) {
      throw new Error('User with this email or username already exists');
    }

    // Hash password
    const passwordHash = await bcrypt.hash(userData.password, 10);

    const newUser = {
      id: fileStorage.generateId(),
      email: userData.email,
      username: userData.username,
      displayName: userData.displayName,
      passwordHash,
      role: userData.role || 'user',
      isActive: true,
      isVerified: false,
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString()
    };

    users.push(newUser);
    await fileStorage.save('users', users);

    return this.sanitizeUser(newUser);
  }

  async updateUser(id, updates) {
    const users = await fileStorage.getAll('users');
    const userIndex = users.findIndex(u => u.id === id);
    
    if (userIndex === -1) {
      throw new Error('User not found');
    }

    // Don't allow updating id, email, passwordHash, or createdAt
    const allowedUpdates = ['username', 'displayName', 'isActive', 'role'];
    const sanitizedUpdates = {};
    
    for (const key of allowedUpdates) {
      if (updates[key] !== undefined) {
        sanitizedUpdates[key] = updates[key];
      }
    }

    users[userIndex] = {
      ...users[userIndex],
      ...sanitizedUpdates,
      updatedAt: new Date().toISOString()
    };

    await fileStorage.save('users', users);

    return this.sanitizeUser(users[userIndex]);
  }

  async validatePassword(email, password) {
    const user = await this.getUserByEmail(email);
    if (!user) {
      return null;
    }

    const isValid = await bcrypt.compare(password, user.passwordHash);
    return isValid ? user : null;
  }

  async changePassword(userId, currentPassword, newPassword) {
    const users = await fileStorage.getAll('users');
    const userIndex = users.findIndex(u => u.id === userId);
    
    if (userIndex === -1) {
      throw new Error('User not found');
    }

    const user = users[userIndex];
    
    // Verify current password
    const isCurrentValid = await bcrypt.compare(currentPassword, user.passwordHash);
    if (!isCurrentValid) {
      throw new Error('Current password is incorrect');
    }

    // Hash new password
    const newPasswordHash = await bcrypt.hash(newPassword, 10);

    users[userIndex] = {
      ...user,
      passwordHash: newPasswordHash,
      updatedAt: new Date().toISOString()
    };

    await fileStorage.save('users', users);

    return { message: 'Password changed successfully' };
  }

  sanitizeUser(user) {
    const { passwordHash, ...sanitizedUser } = user;
    return sanitizedUser;
  }

  async searchUsers(query) {
    const users = await fileStorage.getAll('users');
    const searchTerm = query.toLowerCase();
    
    const filteredUsers = users.filter(user => 
      user.username.toLowerCase().includes(searchTerm) ||
      user.displayName.toLowerCase().includes(searchTerm) ||
      user.email.toLowerCase().includes(searchTerm)
    );

    return filteredUsers.map(user => this.sanitizeUser(user));
  }
}

module.exports = new UserService();
```

### Step 2: JWT Authentication Service
**Duration**: 45 minutes

#### Implementation

**Create auth service (`src/services/authService.js`):**
```javascript
const jwt = require('jsonwebtoken');
const userService = require('./userService');

class AuthService {
  constructor() {
    this.jwtSecret = process.env.JWT_SECRET || 'your-super-secret-key-change-in-production';
    this.jwtExpiry = process.env.JWT_EXPIRY || '24h';
  }

  generateToken(user) {
    const payload = {
      id: user.id,
      email: user.email,
      username: user.username,
      role: user.role
    };

    return jwt.sign(payload, this.jwtSecret, {
      expiresIn: this.jwtExpiry,
      issuer: 'chat-service',
      audience: 'chat-users'
    });
  }

  verifyToken(token) {
    try {
      const decoded = jwt.verify(token, this.jwtSecret);
      return decoded;
    } catch (error) {
      if (error.name === 'TokenExpiredError') {
        throw new Error('Token expired');
      }
      if (error.name === 'JsonWebTokenError') {
        throw new Error('Invalid token');
      }
      throw new Error('Token verification failed');
    }
  }

  async register(userData) {
    // Validate required fields
    if (!userData.email || !userData.password || !userData.username || !userData.displayName) {
      throw new Error('Email, password, username, and display name are required');
    }

    // Validate email format
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!emailRegex.test(userData.email)) {
      throw new Error('Invalid email format');
    }

    // Validate password strength
    if (userData.password.length < 6) {
      throw new Error('Password must be at least 6 characters long');
    }

    const user = await userService.createUser(userData);
    const token = this.generateToken(user);

    return {
      user,
      token
    };
  }

  async login(email, password) {
    if (!email || !password) {
      throw new Error('Email and password are required');
    }

    const user = await userService.validatePassword(email, password);
    if (!user) {
      throw new Error('Invalid email or password');
    }

    if (!user.isActive) {
      throw new Error('Account is deactivated');
    }

    const token = this.generateToken(user);
    const sanitizedUser = userService.sanitizeUser(user);

    return {
      user: sanitizedUser,
      token
    };
  }

  async refreshToken(oldToken) {
    try {
      const decoded = this.verifyToken(oldToken);
      const user = await userService.getUserById(decoded.id);
      
      if (!user.isActive) {
        throw new Error('Account is deactivated');
      }

      const newToken = this.generateToken(user);
      return {
        user,
        token: newToken
      };
    } catch (error) {
      throw new Error('Token refresh failed: ' + error.message);
    }
  }
}

module.exports = new AuthService();
```

### Step 3: Authentication Middleware
**Duration**: 30 minutes

#### Implementation

**Create auth middleware (`src/middleware/auth.js`):**
```javascript
const authService = require('../services/authService');

class AuthMiddleware {
  // Require authentication
  requireAuth(req, res, next) {
    try {
      const authHeader = req.headers.authorization;
      
      if (!authHeader) {
        return res.status(401).json({
          success: false,
          error: 'No authorization header provided'
        });
      }

      const token = authHeader.split(' ')[1]; // Bearer TOKEN
      
      if (!token) {
        return res.status(401).json({
          success: false,
          error: 'No token provided'
        });
      }

      const decoded = authService.verifyToken(token);
      req.user = decoded;
      next();
    } catch (error) {
      return res.status(401).json({
        success: false,
        error: error.message
      });
    }
  }

  // Optional authentication (for public routes that can benefit from user context)
  optionalAuth(req, res, next) {
    try {
      const authHeader = req.headers.authorization;
      
      if (authHeader) {
        const token = authHeader.split(' ')[1];
        if (token) {
          const decoded = authService.verifyToken(token);
          req.user = decoded;
        }
      }
      
      next();
    } catch (error) {
      // Continue without user context if token is invalid
      next();
    }
  }

  // Require specific role
  requireRole(roles) {
    return (req, res, next) => {
      if (!req.user) {
        return res.status(401).json({
          success: false,
          error: 'Authentication required'
        });
      }

      if (!roles.includes(req.user.role)) {
        return res.status(403).json({
          success: false,
          error: 'Insufficient permissions'
        });
      }

      next();
    };
  }

  // Resource ownership check
  requireOwnership(getUserId) {
    return (req, res, next) => {
      if (!req.user) {
        return res.status(401).json({
          success: false,
          error: 'Authentication required'
        });
      }

      const resourceUserId = getUserId(req);
      
      if (req.user.id !== resourceUserId && req.user.role !== 'admin') {
        return res.status(403).json({
          success: false,
          error: 'Access denied'
        });
      }

      next();
    };
  }
}

module.exports = new AuthMiddleware();
```

### Step 4: Enhanced Controllers
**Duration**: 1 hour

#### Implementation

**Create auth controller (`src/controllers/authController.js`):**
```javascript
const BaseController = require('./baseController');
const authService = require('../services/authService');
const userService = require('../services/userService');

class AuthController extends BaseController {
  // POST /api/auth/register
  register = this.asyncHandler(async (req, res) => {
    try {
      const result = await authService.register(req.body);
      this.success(res, result, 'User registered successfully', 201);
    } catch (error) {
      if (error.message.includes('already exists') || 
          error.message.includes('required') ||
          error.message.includes('Invalid email') ||
          error.message.includes('Password must')) {
        return this.error(res, error.message, 422);
      }
      throw error;
    }
  });

  // POST /api/auth/login
  login = this.asyncHandler(async (req, res) => {
    try {
      const result = await authService.login(req.body.email, req.body.password);
      this.success(res, result, 'Login successful');
    } catch (error) {
      if (error.message.includes('Invalid email') ||
          error.message.includes('required') ||
          error.message.includes('deactivated')) {
        return this.error(res, error.message, 401);
      }
      throw error;
    }
  });

  // POST /api/auth/refresh
  refreshToken = this.asyncHandler(async (req, res) => {
    try {
      const { token } = req.body;
      if (!token) {
        return this.error(res, 'Refresh token is required', 400);
      }

      const result = await authService.refreshToken(token);
      this.success(res, result, 'Token refreshed successfully');
    } catch (error) {
      return this.error(res, error.message, 401);
    }
  });

  // GET /api/auth/me
  getCurrentUser = this.asyncHandler(async (req, res) => {
    try {
      const user = await userService.getUserById(req.user.id);
      this.success(res, user, 'User profile retrieved successfully');
    } catch (error) {
      if (error.message === 'User not found') {
        return this.error(res, 'User not found', 404);
      }
      throw error;
    }
  });

  // PUT /api/auth/profile
  updateProfile = this.asyncHandler(async (req, res) => {
    try {
      const updatedUser = await userService.updateUser(req.user.id, req.body);
      this.success(res, updatedUser, 'Profile updated successfully');
    } catch (error) {
      if (error.message === 'User not found') {
        return this.error(res, 'User not found', 404);
      }
      throw error;
    }
  });

  // PUT /api/auth/change-password
  changePassword = this.asyncHandler(async (req, res) => {
    this.validateRequired(req.body, ['currentPassword', 'newPassword']);
    
    try {
      const result = await userService.changePassword(
        req.user.id,
        req.body.currentPassword,
        req.body.newPassword
      );
      this.success(res, null, result.message);
    } catch (error) {
      if (error.message.includes('incorrect') || error.message === 'User not found') {
        return this.error(res, error.message, 400);
      }
      throw error;
    }
  });
}

module.exports = new AuthController();
```

**Enhance room controller with authentication (`src/controllers/roomController.js`):**
```javascript
const BaseController = require('./baseController');
const roomService = require('../services/roomService');

class RoomController extends BaseController {
  // GET /api/rooms (now with user context)
  list = this.asyncHandler(async (req, res) => {
    const { search } = req.query;
    const userId = req.user?.id; // Optional auth provides user context
    
    let rooms;
    if (search) {
      rooms = await roomService.searchRooms(search, userId);
    } else {
      rooms = await roomService.getAllRooms(userId);
    }

    this.success(res, rooms, 'Rooms retrieved successfully');
  });

  // GET /api/rooms/:id (now checks access permissions)
  getById = this.asyncHandler(async (req, res) => {
    const { id } = req.params;
    const userId = req.user?.id;
    
    try {
      const room = await roomService.getRoomById(id, userId);
      this.success(res, room, 'Room retrieved successfully');
    } catch (error) {
      if (error.message === 'Room not found') {
        return this.error(res, 'Room not found', 404);
      }
      if (error.message === 'Access denied') {
        return this.error(res, 'Access denied to this private room', 403);
      }
      throw error;
    }
  });

  // POST /api/rooms (now requires authentication and sets creator)
  create = this.asyncHandler(async (req, res) => {
    this.validateRequired(req.body, ['name']);
    
    try {
      // Add creator information
      const roomData = {
        ...req.body,
        createdBy: req.user.id
      };
      
      const room = await roomService.createRoom(roomData);
      this.success(res, room, 'Room created successfully', 201);
    } catch (error) {
      if (error.message.includes('already exists')) {
        return this.error(res, error.message, 422);
      }
      throw error;
    }
  });

  // PUT /api/rooms/:id (now checks ownership)
  update = this.asyncHandler(async (req, res) => {
    const { id } = req.params;
    
    try {
      const room = await roomService.updateRoom(id, req.body, req.user.id, req.user.role);
      this.success(res, room, 'Room updated successfully');
    } catch (error) {
      if (error.message === 'Room not found') {
        return this.error(res, 'Room not found', 404);
      }
      if (error.message === 'Access denied') {
        return this.error(res, 'Only room creator or admin can update this room', 403);
      }
      throw error;
    }
  });

  // DELETE /api/rooms/:id (now checks ownership or admin role)
  delete = this.asyncHandler(async (req, res) => {
    const { id } = req.params;
    
    try {
      const result = await roomService.deleteRoom(id, req.user.id, req.user.role);
      this.success(res, null, result.message);
    } catch (error) {
      if (error.message === 'Room not found') {
        return this.error(res, 'Room not found', 404);
      }
      if (error.message === 'Access denied') {
        return this.error(res, 'Only room creator or admin can delete this room', 403);
      }
      throw error;
    }
  });

  // POST /api/rooms/:id/join (new endpoint)
  joinRoom = this.asyncHandler(async (req, res) => {
    const { id } = req.params;
    
    try {
      const result = await roomService.joinRoom(id, req.user.id);
      this.success(res, result, 'Successfully joined room');
    } catch (error) {
      if (error.message === 'Room not found') {
        return this.error(res, 'Room not found', 404);
      }
      if (error.message.includes('already a member')) {
        return this.error(res, error.message, 422);
      }
      throw error;
    }
  });

  // POST /api/rooms/:id/leave (new endpoint)
  leaveRoom = this.asyncHandler(async (req, res) => {
    const { id } = req.params;
    
    try {
      const result = await roomService.leaveRoom(id, req.user.id);
      this.success(res, null, result.message);
    } catch (error) {
      if (error.message === 'Room not found') {
        return this.error(res, 'Room not found', 404);
      }
      if (error.message.includes('not a member')) {
        return this.error(res, error.message, 422);
      }
      throw error;
    }
  });

  // GET /api/rooms/stats (enhanced with user context)
  getStats = this.asyncHandler(async (req, res) => {
    const userId = req.user?.id;
    const stats = await roomService.getRoomStats(userId);
    this.success(res, stats, 'Room statistics retrieved successfully');
  });
}

module.exports = new RoomController();
```

### Step 5: Enhanced Room Service
**Duration**: 45 minutes

#### Implementation

**Enhance room service with authentication (`src/services/roomService.js`):**
```javascript
const fileStorage = require('./fileStorage');

class RoomService {
  async getAllRooms(userId = null) {
    const rooms = await fileStorage.getAll('rooms');
    const userRooms = await this.getUserRooms(userId);
    
    // Filter rooms based on privacy and user access
    const accessibleRooms = rooms.filter(room => {
      if (!room.isActive) return false;
      
      // Public rooms are visible to everyone
      if (!room.isPrivate) return true;
      
      // Private rooms only visible to members
      if (userId && userRooms.includes(room.id)) return true;
      
      return false;
    });

    // Add participant count and recent activity
    const enrichedRooms = await Promise.all(accessibleRooms.map(async (room) => {
      const participantCount = await this.getRoomParticipantCount(room.id);
      const lastActivity = await this.getLastActivity(room.id);
      const isUserMember = userId ? userRooms.includes(room.id) : false;
      
      return {
        ...room,
        participantCount,
        lastActivity,
        isUserMember
      };
    }));

    return enrichedRooms;
  }

  async getRoomById(id, userId = null) {
    const rooms = await fileStorage.getAll('rooms');
    const room = rooms.find(r => r.id === id);
    
    if (!room) {
      throw new Error('Room not found');
    }

    // Check access permissions for private rooms
    if (room.isPrivate && userId) {
      const userRooms = await this.getUserRooms(userId);
      if (!userRooms.includes(id)) {
        throw new Error('Access denied');
      }
    } else if (room.isPrivate && !userId) {
      throw new Error('Access denied');
    }

    const participantCount = await this.getRoomParticipantCount(id);
    const lastActivity = await this.getLastActivity(id);
    const isUserMember = userId ? (await this.getUserRooms(userId)).includes(id) : false;

    return {
      ...room,
      participantCount,
      lastActivity,
      isUserMember
    };
  }

  async createRoom(roomData) {
    const rooms = await fileStorage.getAll('rooms');
    
    // Check if room with same name exists
    const existingRoom = rooms.find(r => 
      r.name.toLowerCase() === roomData.name.toLowerCase() && r.isActive
    );
    
    if (existingRoom) {
      throw new Error('Room with this name already exists');
    }

    const newRoom = {
      id: fileStorage.generateId(),
      name: roomData.name,
      description: roomData.description || '',
      isPrivate: roomData.isPrivate || false,
      maxParticipants: roomData.maxParticipants || 50,
      createdBy: roomData.createdBy,
      isActive: true,
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString()
    };

    rooms.push(newRoom);
    await fileStorage.save('rooms', rooms);

    // Auto-join creator to the room
    await this.joinRoom(newRoom.id, roomData.createdBy);

    return newRoom;
  }

  async updateRoom(id, updates, userId, userRole) {
    const rooms = await fileStorage.getAll('rooms');
    const roomIndex = rooms.findIndex(r => r.id === id);
    
    if (roomIndex === -1) {
      throw new Error('Room not found');
    }

    const room = rooms[roomIndex];
    
    // Check permissions (creator or admin)
    if (room.createdBy !== userId && userRole !== 'admin') {
      throw new Error('Access denied');
    }

    // Don't allow updating id, createdBy, or createdAt
    const allowedUpdates = ['name', 'description', 'isPrivate', 'maxParticipants', 'isActive'];
    const sanitizedUpdates = {};
    
    for (const key of allowedUpdates) {
      if (updates[key] !== undefined) {
        sanitizedUpdates[key] = updates[key];
      }
    }

    rooms[roomIndex] = {
      ...room,
      ...sanitizedUpdates,
      updatedAt: new Date().toISOString()
    };

    await fileStorage.save('rooms', rooms);

    return rooms[roomIndex];
  }

  async deleteRoom(id, userId, userRole) {
    const rooms = await fileStorage.getAll('rooms');
    const roomIndex = rooms.findIndex(r => r.id === id);
    
    if (roomIndex === -1) {
      throw new Error('Room not found');
    }

    const room = rooms[roomIndex];
    
    // Check permissions (creator or admin)
    if (room.createdBy !== userId && userRole !== 'admin') {
      throw new Error('Access denied');
    }

    // Soft delete - mark as inactive
    rooms[roomIndex].isActive = false;
    rooms[roomIndex].updatedAt = new Date().toISOString();
    
    await fileStorage.save('rooms', rooms);
    
    return { message: 'Room deleted successfully' };
  }

  async joinRoom(roomId, userId) {
    // Check if room exists
    const room = await this.getRoomById(roomId, userId);
    
    const userRooms = await this.getUserRooms(userId);
    
    if (userRooms.includes(roomId)) {
      throw new Error('User is already a member of this room');
    }

    userRooms.push(roomId);
    await this.saveUserRooms(userId, userRooms);

    return { message: 'Successfully joined room', roomName: room.name };
  }

  async leaveRoom(roomId, userId) {
    const userRooms = await this.getUserRooms(userId);
    
    if (!userRooms.includes(roomId)) {
      throw new Error('User is not a member of this room');
    }

    const filteredRooms = userRooms.filter(id => id !== roomId);
    await this.saveUserRooms(userId, filteredRooms);

    return { message: 'Successfully left room' };
  }

  async getUserRooms(userId) {
    if (!userId) return [];
    
    const userRooms = await fileStorage.getAll('userRooms');
    const userRoomData = userRooms.find(ur => ur.userId === userId);
    return userRoomData ? userRoomData.roomIds : [];
  }

  async saveUserRooms(userId, roomIds) {
    const userRooms = await fileStorage.getAll('userRooms');
    const userIndex = userRooms.findIndex(ur => ur.userId === userId);
    
    const userData = {
      userId,
      roomIds,
      updatedAt: new Date().toISOString()
    };

    if (userIndex === -1) {
      userData.createdAt = new Date().toISOString();
      userRooms.push(userData);
    } else {
      userRooms[userIndex] = userData;
    }

    await fileStorage.save('userRooms', userRooms);
  }

  async getRoomParticipantCount(roomId) {
    const userRooms = await fileStorage.getAll('userRooms');
    return userRooms.filter(ur => ur.roomIds.includes(roomId)).length;
  }

  async getLastActivity(roomId) {
    const messages = await fileStorage.getAll('messages');
    const roomMessages = messages.filter(m => m.roomId === roomId);
    
    if (roomMessages.length === 0) {
      return null;
    }

    // Sort by creation date and get the latest
    roomMessages.sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));
    return roomMessages[0].createdAt;
  }

  async getRoomStats(userId = null) {
    const rooms = await this.getAllRooms(userId);
    const userRooms = userId ? await this.getUserRooms(userId) : [];
    
    const stats = {
      totalRooms: rooms.length,
      userRooms: userRooms.length,
      publicRooms: rooms.filter(r => !r.isPrivate).length,
      privateRooms: rooms.filter(r => r.isPrivate).length,
      totalParticipants: rooms.reduce((sum, room) => sum + room.participantCount, 0),
      averageParticipants: rooms.length > 0 
        ? Math.round(rooms.reduce((sum, room) => sum + room.participantCount, 0) / rooms.length)
        : 0,
      mostPopularRoom: rooms.length > 0
        ? rooms.reduce((max, room) => room.participantCount > max.participantCount ? room : max)
        : null
    };

    return stats;
  }

  async searchRooms(query, userId = null) {
    const rooms = await this.getAllRooms(userId);
    const searchTerm = query.toLowerCase();
    
    const filteredRooms = rooms.filter(room => 
      room.name.toLowerCase().includes(searchTerm) ||
      room.description.toLowerCase().includes(searchTerm)
    );

    return filteredRooms;
  }
}

module.exports = new RoomService();
```

### Step 6: Update Routes with Authentication
**Duration**: 30 minutes

#### Implementation

**Create auth routes (`src/routes/authRoutes.js`):**
```javascript
const express = require('express');
const authController = require('../controllers/authController');
const authMiddleware = require('../middleware/auth');

const router = express.Router();

// Public routes
router.post('/register', authController.register);
router.post('/login', authController.login);
router.post('/refresh', authController.refreshToken);

// Protected routes
router.get('/me', authMiddleware.requireAuth, authController.getCurrentUser);
router.put('/profile', authMiddleware.requireAuth, authController.updateProfile);
router.put('/change-password', authMiddleware.requireAuth, authController.changePassword);

module.exports = router;
```

**Update room routes (`src/routes/roomRoutes.js`):**
```javascript
const express = require('express');
const roomController = require('../controllers/roomController');
const authMiddleware = require('../middleware/auth');

const router = express.Router();

// Public routes (with optional auth for user context)
router.get('/', authMiddleware.optionalAuth, roomController.list);
router.get('/stats', authMiddleware.optionalAuth, roomController.getStats);
router.get('/:id', authMiddleware.optionalAuth, roomController.getById);

// Protected routes (require authentication)
router.post('/', authMiddleware.requireAuth, roomController.create);
router.put('/:id', authMiddleware.requireAuth, roomController.update);
router.delete('/:id', authMiddleware.requireAuth, roomController.delete);

// Room membership routes
router.post('/:id/join', authMiddleware.requireAuth, roomController.joinRoom);
router.post('/:id/leave', authMiddleware.requireAuth, roomController.leaveRoom);

module.exports = router;
```

**Update main app (`src/app.js`):**
```javascript
const express = require('express');
const cors = require('cors');
const morgan = require('morgan');
const helmet = require('helmet');

const roomRoutes = require('./routes/roomRoutes');
const messageRoutes = require('./routes/messageRoutes');
const roomMessageRoutes = require('./routes/roomMessageRoutes');
const authRoutes = require('./routes/authRoutes');

require('dotenv').config();

const app = express();
const PORT = process.env.PORT || 3000;

// Middleware
app.use(helmet());
app.use(cors());
app.use(morgan('combined'));
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true }));

// Health check
app.get('/health', (req, res) => {
  res.json({ 
    status: 'ok', 
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    version: process.env.npm_package_version || '1.0.0',
    features: ['authentication', 'file-storage']
  });
});

// API routes
app.use('/api/auth', authRoutes);
app.use('/api/rooms', roomRoutes);
app.use('/api/messages', messageRoutes);
app.use('/api/rooms/:roomId/messages', roomMessageRoutes);

// Error handling middleware
app.use((err, req, res, next) => {
  console.error('Error:', err);
  
  // Validation errors
  if (err.message.includes('Missing required fields')) {
    return res.status(400).json({
      success: false,
      error: err.message
    });
  }
  
  // Generic server error
  res.status(500).json({
    success: false,
    error: 'Internal server error',
    ...(process.env.NODE_ENV === 'development' && { details: err.message })
  });
});

// 404 handler
app.use('*', (req, res) => {
  res.status(404).json({
    success: false,
    error: 'Route not found'
  });
});

app.listen(PORT, () => {
  console.log(`🚀 Chat service running on port ${PORT}`);
  console.log(`🔐 Authentication enabled`);
  console.log(`🔗 Health check: http://localhost:${PORT}/health`);
  console.log(`📡 API base URL: http://localhost:${PORT}/api`);
});

module.exports = app;
```

## Testing Your Enhanced APIs

### 1. Register a new user
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123",
    "username": "testuser",
    "displayName": "Test User"
  }'
```

### 2. Login and get token
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123"
  }'
```

### 3. Use token to create protected room
```bash
curl -X POST http://localhost:3000/api/rooms \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -d '{
    "name": "Private Room",
    "description": "My private room",
    "isPrivate": true
  }'
```

### 4. Join a room
```bash
curl -X POST http://localhost:3000/api/rooms/ROOM_ID/join \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

## Progressive Enhancement Complete!

You've now successfully enhanced your basic file-based APIs with authentication! Notice how:

1. **Existing APIs still work** for public access
2. **Enhanced APIs provide user context** when authenticated
3. **New protected endpoints** require authentication
4. **User ownership** is enforced for room operations
5. **Role-based access** is implemented for admin operations

## Next Steps

After completing this phase, you'll have:

✅ JWT-based authentication system  
✅ User registration and login  
✅ Protected API routes  
✅ Enhanced APIs with user context  
✅ Room ownership and permissions  
✅ Role-based access control  

**Continue to**: [07-websocket-basic](../07-websocket-basic/) - Add real-time features to your authenticated APIs

## Common Issues & Solutions

**Issue**: "Invalid token" errors
**Solution**: Check that JWT_SECRET is consistent and token format is "Bearer TOKEN"

**Issue**: CORS errors with authentication
**Solution**: Ensure Authorization header is allowed in CORS configuration

**Issue**: File permission errors
**Solution**: Check that userRooms.json file can be created in data directory

**Issue**: Password validation failing
**Solution**: Ensure password is at least 6 characters and bcrypt is working properly
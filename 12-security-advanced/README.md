# 🔐 Security Implementation

## 🎯 Learning Objectives
- Implement comprehensive authentication and authorization
- Learn security best practices for web applications
- Set up API rate limiting and DDoS protection
- Understand input validation and sanitization
- Implement security headers and HTTPS

## 🚀 What We'll Build

Complete security framework:
- **Multi-Factor Authentication** - TOTP and SMS
- **Role-Based Access Control** - Granular permissions
- **API Security** - Rate limiting, validation, monitoring
- **Data Protection** - Encryption, sanitization
- **Security Monitoring** - Intrusion detection, audit logs

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Client    │───►│  Security   │───►│  Application│
│             │    │   Gateway   │    │   Services  │
│ • Auth      │    │ • Auth      │    │ • RBAC      │
│ • MFA       │    │ • Rate Limit│    │ • Input Val │
│ • Session   │    │ • WAF       │    │ • Audit Log │
└─────────────┘    └─────────────┘    └─────────────┘
```

---

## 🛡️ Security Framework Design

### **Security Layers**

#### **1. Network Security**
- **HTTPS/TLS** - Encryption in transit
- **WAF** - Web Application Firewall
- **DDoS Protection** - Traffic filtering
- **IP Whitelisting** - Trusted sources

#### **2. Authentication & Authorization**
- **Multi-Factor Auth** - TOTP, SMS, email
- **JWT Tokens** - Stateless authentication
- **RBAC** - Role-based access control
- **OAuth2/OpenID** - Third-party integration

#### **3. Input Security**
- **Validation** - Schema validation
- **Sanitization** - XSS prevention
- **Rate Limiting** - API abuse prevention
- **CSRF Protection** - Cross-site request forgery

#### **4. Data Security**
- **Encryption** - Data at rest
- **Hashing** - Password security
- **Masking** - Sensitive data protection
- **Backup Security** - Encrypted backups

---

## 🟢 Advanced Authentication (Node.js)

### **Multi-Factor Authentication**

**src/services/MFAService.js**
```javascript
const speakeasy = require('speakeasy');
const qrcode = require('qrcode');
const twilio = require('twilio');
const crypto = require('crypto');

class MFAService {
  constructor() {
    this.twilioClient = twilio(
      process.env.TWILIO_ACCOUNT_SID,
      process.env.TWILIO_AUTH_TOKEN
    );
  }

  // Generate TOTP secret for user
  async generateTOTPSecret(userId, email) {
    const secret = speakeasy.generateSecret({
      name: `ChatApp:${email}`,
      issuer: 'ChatApp',
      length: 20
    });

    // Store secret in database (encrypted)
    await this.storeTOTPSecret(userId, secret.base32);

    // Generate QR code
    const qrCodeUrl = await qrcode.toDataURL(secret.otpauth_url);

    return {
      secret: secret.base32,
      qrCode: qrCodeUrl,
      manualEntry: secret.base32
    };
  }

  // Verify TOTP token
  async verifyTOTP(userId, token) {
    try {
      const secret = await this.getTOTPSecret(userId);
      if (!secret) {
        return { valid: false, error: 'TOTP not configured' };
      }

      const verified = speakeasy.totp.verify({
        secret: secret,
        encoding: 'base32',
        token: token,
        window: 2 // Allow for clock skew
      });

      return {
        valid: verified,
        error: verified ? null : 'Invalid TOTP code'
      };
    } catch (error) {
      return { valid: false, error: 'TOTP verification failed' };
    }
  }

  // Enable TOTP for user
  async enableTOTP(userId, token) {
    const verification = await this.verifyTOTP(userId, token);
    if (!verification.valid) {
      throw new Error('Invalid TOTP code');
    }

    // Enable TOTP in database
    await this.updateUserMFA(userId, { totpEnabled: true });

    // Generate backup codes
    const backupCodes = await this.generateBackupCodes(userId);

    return {
      enabled: true,
      backupCodes: backupCodes
    };
  }

  // Send SMS code
  async sendSMSCode(userId, phoneNumber) {
    const code = this.generateSMSCode();
    
    // Store code temporarily (5 minutes)
    await this.storeSMSCode(userId, code, 300);

    // Send via Twilio
    try {
      await this.twilioClient.messages.create({
        body: `Your ChatApp verification code is: ${code}`,
        from: process.env.TWILIO_PHONE_NUMBER,
        to: phoneNumber
      });

      return { sent: true };
    } catch (error) {
      throw new Error('Failed to send SMS code');
    }
  }

  // Verify SMS code
  async verifySMSCode(userId, code) {
    const storedCode = await this.getSMSCode(userId);
    
    if (!storedCode) {
      return { valid: false, error: 'Code expired or not found' };
    }

    if (storedCode !== code) {
      return { valid: false, error: 'Invalid SMS code' };
    }

    // Remove used code
    await this.deleteSMSCode(userId);

    return { valid: true };
  }

  // Generate backup codes
  async generateBackupCodes(userId, count = 10) {
    const codes = [];
    
    for (let i = 0; i < count; i++) {
      codes.push(this.generateBackupCode());
    }

    // Store hashed backup codes
    const hashedCodes = codes.map(code => ({
      code: this.hashBackupCode(code),
      used: false,
      createdAt: new Date()
    }));

    await this.storeBackupCodes(userId, hashedCodes);

    return codes; // Return unhashed codes to user
  }

  // Verify backup code
  async verifyBackupCode(userId, code) {
    const backupCodes = await this.getBackupCodes(userId);
    const hashedCode = this.hashBackupCode(code);

    const matchingCode = backupCodes.find(
      bc => bc.code === hashedCode && !bc.used
    );

    if (!matchingCode) {
      return { valid: false, error: 'Invalid or used backup code' };
    }

    // Mark code as used
    await this.markBackupCodeUsed(userId, hashedCode);

    return { valid: true };
  }

  // Comprehensive MFA verification
  async verifyMFA(userId, mfaData) {
    const { method, code } = mfaData;

    switch (method) {
      case 'totp':
        return await this.verifyTOTP(userId, code);
      case 'sms':
        return await this.verifySMSCode(userId, code);
      case 'backup':
        return await this.verifyBackupCode(userId, code);
      default:
        return { valid: false, error: 'Invalid MFA method' };
    }
  }

  // Helper methods
  generateSMSCode() {
    return Math.floor(100000 + Math.random() * 900000).toString();
  }

  generateBackupCode() {
    return crypto.randomBytes(5).toString('hex').toUpperCase();
  }

  hashBackupCode(code) {
    return crypto.createHash('sha256').update(code).digest('hex');
  }

  // Database methods (implement based on your DB)
  async storeTOTPSecret(userId, secret) {
    // Implement database storage
  }

  async getTOTPSecret(userId) {
    // Implement database retrieval
  }

  async storeSMSCode(userId, code, ttl) {
    // Implement Redis/cache storage with TTL
  }

  async getSMSCode(userId) {
    // Implement cache retrieval
  }
}

module.exports = new MFAService();
```

### **Role-Based Access Control**

**src/middleware/rbac.js**
```javascript
const jwt = require('jsonwebtoken');

class RBACMiddleware {
  constructor() {
    // Define permission hierarchy
    this.permissions = {
      // User permissions
      'user:read': ['user', 'moderator', 'admin'],
      'user:update': ['admin'],
      'user:delete': ['admin'],

      // Room permissions
      'room:read': ['user', 'moderator', 'admin'],
      'room:create': ['user', 'moderator', 'admin'],
      'room:update': ['moderator', 'admin'],
      'room:delete': ['admin'],
      'room:moderate': ['moderator', 'admin'],

      // Message permissions
      'message:read': ['user', 'moderator', 'admin'],
      'message:create': ['user', 'moderator', 'admin'],
      'message:update': ['user', 'moderator', 'admin'], // Own messages
      'message:delete': ['moderator', 'admin'],
      'message:moderate': ['moderator', 'admin'],

      // Admin permissions
      'analytics:read': ['admin'],
      'system:configure': ['admin'],
      'audit:read': ['admin']
    };

    // Role hierarchy (higher roles inherit lower role permissions)
    this.roleHierarchy = {
      'admin': ['moderator', 'user'],
      'moderator': ['user'],
      'user': []
    };
  }

  // Check if role has permission
  hasPermission(userRole, requiredPermission) {
    const allowedRoles = this.permissions[requiredPermission];
    if (!allowedRoles) return false;

    // Check direct permission
    if (allowedRoles.includes(userRole)) return true;

    // Check inherited permissions
    const inheritedRoles = this.roleHierarchy[userRole] || [];
    return inheritedRoles.some(role => allowedRoles.includes(role));
  }

  // Middleware for permission checking
  requirePermission(permission) {
    return (req, res, next) => {
      if (!req.user) {
        return res.status(401).json({
          success: false,
          error: 'Authentication required'
        });
      }

      if (!this.hasPermission(req.user.role, permission)) {
        return res.status(403).json({
          success: false,
          error: `Insufficient permissions. Required: ${permission}`
        });
      }

      next();
    };
  }

  // Resource-based permission (e.g., user can edit own messages)
  requireResourcePermission(permission, resourceCheck) {
    return async (req, res, next) => {
      if (!req.user) {
        return res.status(401).json({
          success: false,
          error: 'Authentication required'
        });
      }

      // Check basic permission first
      if (!this.hasPermission(req.user.role, permission)) {
        return res.status(403).json({
          success: false,
          error: 'Insufficient permissions'
        });
      }

      // Check resource-specific permission
      try {
        const hasAccess = await resourceCheck(req);
        if (!hasAccess) {
          return res.status(403).json({
            success: false,
            error: 'Access denied to this resource'
          });
        }

        next();
      } catch (error) {
        return res.status(500).json({
          success: false,
          error: 'Permission check failed'
        });
      }
    };
  }

  // Multiple permissions (any one required)
  requireAnyPermission(permissions) {
    return (req, res, next) => {
      if (!req.user) {
        return res.status(401).json({
          success: false,
          error: 'Authentication required'
        });
      }

      const hasAnyPermission = permissions.some(permission =>
        this.hasPermission(req.user.role, permission)
      );

      if (!hasAnyPermission) {
        return res.status(403).json({
          success: false,
          error: `Insufficient permissions. Required one of: ${permissions.join(', ')}`
        });
      }

      next();
    };
  }

  // All permissions required
  requireAllPermissions(permissions) {
    return (req, res, next) => {
      if (!req.user) {
        return res.status(401).json({
          success: false,
          error: 'Authentication required'
        });
      }

      const hasAllPermissions = permissions.every(permission =>
        this.hasPermission(req.user.role, permission)
      );

      if (!hasAllPermissions) {
        return res.status(403).json({
          success: false,
          error: `Insufficient permissions. Required all of: ${permissions.join(', ')}`
        });
      }

      next();
    };
  }

  // Get user permissions
  getUserPermissions(userRole) {
    const userPermissions = [];
    
    Object.entries(this.permissions).forEach(([permission, allowedRoles]) => {
      if (this.hasPermission(userRole, permission)) {
        userPermissions.push(permission);
      }
    });

    return userPermissions;
  }
}

module.exports = new RBACMiddleware();
```

### **Advanced Rate Limiting**

**src/middleware/advancedRateLimiting.js**
```javascript
const rateLimit = require('express-rate-limit');
const RedisStore = require('rate-limit-redis');
const redis = require('redis');

class AdvancedRateLimiting {
  constructor() {
    this.redisClient = redis.createClient({
      url: process.env.REDIS_URL || 'redis://localhost:6379'
    });

    this.redisClient.on('error', (err) => {
      console.error('Redis rate limiting error:', err);
    });
  }

  // Basic API rate limiting
  createBasicLimiter() {
    return rateLimit({
      store: new RedisStore({
        client: this.redisClient,
        prefix: 'rl:basic:'
      }),
      windowMs: 15 * 60 * 1000, // 15 minutes
      max: 1000, // requests per window
      message: {
        error: 'Too many requests, please try again later.'
      },
      standardHeaders: true,
      legacyHeaders: false
    });
  }

  // Strict authentication rate limiting
  createAuthLimiter() {
    return rateLimit({
      store: new RedisStore({
        client: this.redisClient,
        prefix: 'rl:auth:'
      }),
      windowMs: 15 * 60 * 1000,
      max: 5, // 5 login attempts per 15 minutes
      skipSuccessfulRequests: true,
      message: {
        error: 'Too many login attempts, please try again later.'
      }
    });
  }

  // User-specific rate limiting
  createUserLimiter(maxRequests = 100, windowMs = 60 * 1000) {
    return rateLimit({
      store: new RedisStore({
        client: this.redisClient,
        prefix: 'rl:user:'
      }),
      windowMs: windowMs,
      max: maxRequests,
      keyGenerator: (req) => {
        return req.user ? `user:${req.user.id}` : `ip:${req.ip}`;
      },
      message: {
        error: 'User rate limit exceeded.'
      }
    });
  }

  // Progressive rate limiting (increases with suspicious activity)
  createProgressiveLimiter() {
    return async (req, res, next) => {
      const key = `progressive:${req.ip}`;
      
      try {
        // Get current violation count
        const violations = await this.redisClient.get(key) || 0;
        const violationCount = parseInt(violations);

        // Calculate dynamic limit based on violations
        let maxRequests = 100; // Base limit
        let windowMs = 60 * 1000; // 1 minute

        if (violationCount > 5) {
          maxRequests = 10; // Severe restriction
          windowMs = 15 * 60 * 1000; // 15 minutes
        } else if (violationCount > 2) {
          maxRequests = 25; // Moderate restriction
          windowMs = 5 * 60 * 1000; // 5 minutes
        }

        // Apply dynamic rate limit
        const limiter = rateLimit({
          windowMs: windowMs,
          max: maxRequests,
          keyGenerator: (req) => req.ip,
          onLimitReached: async (req) => {
            // Increment violation count
            const newCount = violationCount + 1;
            await this.redisClient.setex(key, 24 * 60 * 60, newCount); // 24 hour expiry
            
            // Log security event
            console.warn(`Rate limit violation: ${req.ip} (count: ${newCount})`);
          },
          message: {
            error: `Rate limit exceeded. Restrictions applied due to previous violations.`
          }
        });

        limiter(req, res, next);
      } catch (error) {
        console.error('Progressive rate limiting error:', error);
        next(); // Fail open
      }
    };
  }

  // Endpoint-specific rate limiting
  createEndpointLimiter(endpoint, limits) {
    return rateLimit({
      store: new RedisStore({
        client: this.redisClient,
        prefix: `rl:endpoint:${endpoint}:`
      }),
      windowMs: limits.windowMs || 60 * 1000,
      max: limits.max || 60,
      message: {
        error: `Rate limit exceeded for ${endpoint}.`
      }
    });
  }

  // Bot detection and rate limiting
  createBotDetectionLimiter() {
    return async (req, res, next) => {
      const userAgent = req.headers['user-agent'] || '';
      const suspiciousPatterns = [
        /bot/i, /crawler/i, /spider/i, /scraper/i,
        /curl/i, /wget/i, /python/i, /node/i
      ];

      const isSuspicious = suspiciousPatterns.some(pattern => 
        pattern.test(userAgent)
      );

      if (isSuspicious) {
        // Apply stricter limits for suspicious agents
        const botLimiter = rateLimit({
          windowMs: 60 * 1000,
          max: 10, // Very restrictive
          message: {
            error: 'Automated requests detected. Access restricted.'
          }
        });

        return botLimiter(req, res, next);
      }

      next();
    };
  }

  // Distributed rate limiting across multiple instances
  createDistributedLimiter() {
    return rateLimit({
      store: new RedisStore({
        client: this.redisClient,
        prefix: 'rl:distributed:'
      }),
      windowMs: 60 * 1000,
      max: async (req) => {
        // Dynamic limits based on system load
        const serverLoad = await this.getServerLoad();
        
        if (serverLoad > 80) return 50; // Reduce load under high usage
        if (serverLoad > 60) return 75;
        return 100; // Normal limit
      },
      keyGenerator: (req) => {
        // Use user ID if authenticated, otherwise IP
        return req.user ? `user:${req.user.id}` : `ip:${req.ip}`;
      }
    });
  }

  // Rate limiting with priority queues
  createPriorityLimiter() {
    return async (req, res, next) => {
      const userRole = req.user?.role || 'anonymous';
      const priorities = {
        'admin': { max: 1000, windowMs: 60 * 1000 },
        'moderator': { max: 500, windowMs: 60 * 1000 },
        'user': { max: 100, windowMs: 60 * 1000 },
        'anonymous': { max: 20, windowMs: 60 * 1000 }
      };

      const limits = priorities[userRole] || priorities['anonymous'];

      const limiter = rateLimit({
        store: new RedisStore({
          client: this.redisClient,
          prefix: `rl:priority:${userRole}:`
        }),
        windowMs: limits.windowMs,
        max: limits.max,
        keyGenerator: (req) => req.user?.id || req.ip,
        message: {
          error: `Rate limit exceeded for ${userRole} level access.`
        }
      });

      limiter(req, res, next);
    };
  }

  // Get current server load (implement based on your monitoring)
  async getServerLoad() {
    // This could integrate with your monitoring system
    // For now, return a mock value
    return Math.random() * 100;
  }

  // Cleanup method
  async cleanup() {
    await this.redisClient.quit();
  }
}

module.exports = new AdvancedRateLimiting();
```

### **Input Validation & Sanitization**

**src/middleware/security.js**
```javascript
const { body, param, query, validationResult } = require('express-validator');
const DOMPurify = require('isomorphic-dompurify');
const xss = require('xss');
const validator = require('validator');

class SecurityMiddleware {
  constructor() {
    this.xssOptions = {
      whiteList: {}, // No HTML tags allowed
      stripIgnoreTag: true,
      stripIgnoreTagBody: ['script']
    };
  }

  // Input sanitization middleware
  sanitizeInputs() {
    return (req, res, next) => {
      // Sanitize all string inputs
      this.sanitizeObject(req.body);
      this.sanitizeObject(req.query);
      this.sanitizeObject(req.params);

      next();
    };
  }

  // Recursively sanitize object
  sanitizeObject(obj) {
    if (!obj || typeof obj !== 'object') return;

    Object.keys(obj).forEach(key => {
      if (typeof obj[key] === 'string') {
        // XSS protection
        obj[key] = xss(obj[key], this.xssOptions);
        
        // SQL injection protection (basic)
        obj[key] = obj[key].replace(/[';\"\\]/g, '');
        
        // Trim whitespace
        obj[key] = obj[key].trim();
        
        // Remove null bytes
        obj[key] = obj[key].replace(/\0/g, '');
      } else if (typeof obj[key] === 'object') {
        this.sanitizeObject(obj[key]);
      }
    });
  }

  // Comprehensive message validation
  validateMessage() {
    return [
      body('content')
        .isLength({ min: 1, max: 2000 })
        .withMessage('Message must be 1-2000 characters')
        .custom(this.validateMessageContent),
      
      body('messageType')
        .optional()
        .isIn(['text', 'image', 'file', 'code'])
        .withMessage('Invalid message type'),
      
      body('replyTo')
        .optional()
        .isUUID()
        .withMessage('Invalid reply ID format'),
      
      this.handleValidationErrors
    ];
  }

  // Room validation
  validateRoom() {
    return [
      body('name')
        .isLength({ min: 1, max: 100 })
        .withMessage('Room name must be 1-100 characters')
        .matches(/^[a-zA-Z0-9\s\-_]+$/)
        .withMessage('Room name contains invalid characters'),
      
      body('description')
        .optional()
        .isLength({ max: 500 })
        .withMessage('Description must not exceed 500 characters'),
      
      body('roomType')
        .optional()
        .isIn(['public', 'private', 'direct'])
        .withMessage('Invalid room type'),
      
      this.handleValidationErrors
    ];
  }

  // User registration validation
  validateRegistration() {
    return [
      body('email')
        .isEmail()
        .withMessage('Valid email required')
        .normalizeEmail()
        .custom(this.validateEmailDomain),
      
      body('username')
        .isLength({ min: 3, max: 30 })
        .withMessage('Username must be 3-30 characters')
        .matches(/^[a-zA-Z0-9_]+$/)
        .withMessage('Username can only contain letters, numbers, and underscores')
        .custom(this.validateProfanity),
      
      body('password')
        .isLength({ min: 8, max: 128 })
        .withMessage('Password must be 8-128 characters')
        .custom(this.validatePasswordStrength),
      
      body('displayName')
        .isLength({ min: 1, max: 50 })
        .withMessage('Display name must be 1-50 characters')
        .custom(this.validateProfanity),
      
      this.handleValidationErrors
    ];
  }

  // Custom validation functions
  validateMessageContent(content) {
    // Check for spam patterns
    const spamPatterns = [
      /(.)\1{10,}/, // Repeated characters
      /https?:\/\/[^\s]+/gi, // Multiple URLs
      /@everyone|@here/gi // Mass mentions
    ];

    const hasSpam = spamPatterns.some(pattern => pattern.test(content));
    if (hasSpam) {
      throw new Error('Message contains spam-like content');
    }

    // Check for profanity
    if (this.containsProfanity(content)) {
      throw new Error('Message contains inappropriate content');
    }

    return true;
  }

  validatePasswordStrength(password) {
    const minCriteria = 3;
    let criteriaCount = 0;

    // Check various criteria
    if (/[a-z]/.test(password)) criteriaCount++;
    if (/[A-Z]/.test(password)) criteriaCount++;
    if (/[0-9]/.test(password)) criteriaCount++;
    if (/[^a-zA-Z0-9]/.test(password)) criteriaCount++;

    if (criteriaCount < minCriteria) {
      throw new Error('Password must contain at least 3 of: lowercase, uppercase, numbers, symbols');
    }

    // Check for common passwords
    const commonPasswords = ['password', '123456', 'qwerty', 'admin'];
    if (commonPasswords.includes(password.toLowerCase())) {
      throw new Error('Password is too common');
    }

    return true;
  }

  validateEmailDomain(email) {
    const blockedDomains = ['tempmail.com', '10minutemail.com'];
    const domain = email.split('@')[1];
    
    if (blockedDomains.includes(domain)) {
      throw new Error('Email domain not allowed');
    }

    return true;
  }

  validateProfanity(text) {
    if (this.containsProfanity(text)) {
      throw new Error('Text contains inappropriate content');
    }
    return true;
  }

  // Simple profanity check (replace with proper service)
  containsProfanity(text) {
    const profanityList = ['spam', 'scam']; // Add actual profanity list
    return profanityList.some(word => 
      text.toLowerCase().includes(word.toLowerCase())
    );
  }

  // Handle validation errors
  handleValidationErrors(req, res, next) {
    const errors = validationResult(req);
    
    if (!errors.isEmpty()) {
      return res.status(400).json({
        success: false,
        error: 'Validation failed',
        details: errors.array()
      });
    }

    next();
  }

  // File upload security
  validateFileUpload() {
    return (req, res, next) => {
      if (!req.file) {
        return next();
      }

      const file = req.file;
      const allowedTypes = ['image/jpeg', 'image/png', 'image/gif', 'application/pdf'];
      const maxSize = 10 * 1024 * 1024; // 10MB

      // Check file type
      if (!allowedTypes.includes(file.mimetype)) {
        return res.status(400).json({
          success: false,
          error: 'File type not allowed'
        });
      }

      // Check file size
      if (file.size > maxSize) {
        return res.status(400).json({
          success: false,
          error: 'File too large'
        });
      }

      // Check for malicious file content (basic check)
      if (this.containsMaliciousContent(file.buffer)) {
        return res.status(400).json({
          success: false,
          error: 'File contains potentially malicious content'
        });
      }

      next();
    };
  }

  // Basic malicious content detection
  containsMaliciousContent(buffer) {
    const content = buffer.toString('ascii');
    const maliciousPatterns = [
      /<script/i,
      /javascript:/i,
      /vbscript:/i,
      /onload=/i,
      /onerror=/i
    ];

    return maliciousPatterns.some(pattern => pattern.test(content));
  }

  // CSRF protection
  csrfProtection() {
    return (req, res, next) => {
      // Skip for GET, HEAD, OPTIONS
      if (['GET', 'HEAD', 'OPTIONS'].includes(req.method)) {
        return next();
      }

      const token = req.headers['x-csrf-token'] || req.body._csrf;
      const sessionToken = req.session?.csrfToken;

      if (!token || !sessionToken || token !== sessionToken) {
        return res.status(403).json({
          success: false,
          error: 'CSRF token validation failed'
        });
      }

      next();
    };
  }

  // Generate CSRF token
  generateCSRFToken() {
    return require('crypto').randomBytes(32).toString('hex');
  }
}

module.exports = new SecurityMiddleware();
```

---

## 🔵 Go Security Implementation

### **Security Middleware**

**internal/middleware/security.go**
```go
package middleware

import (
    "net/http"
    "regexp"
    "strings"
    "time"

    "github.com/gin-gonic/gin"
)

// SecurityHeaders adds security headers
func SecurityHeaders() gin.HandlerFunc {
    return func(c *gin.Context) {
        // HTTPS enforcement
        c.Header("Strict-Transport-Security", "max-age=31536000; includeSubDomains; preload")
        
        // XSS protection
        c.Header("X-XSS-Protection", "1; mode=block")
        
        // Content type sniffing protection
        c.Header("X-Content-Type-Options", "nosniff")
        
        // Frame options
        c.Header("X-Frame-Options", "DENY")
        
        // Content Security Policy
        c.Header("Content-Security-Policy", 
            "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:")
        
        // Referrer policy
        c.Header("Referrer-Policy", "strict-origin-when-cross-origin")
        
        // Feature policy
        c.Header("Permissions-Policy", "geolocation=(), microphone=(), camera=()")
        
        c.Next()
    }
}

// InputValidation validates and sanitizes input
func InputValidation() gin.HandlerFunc {
    return func(c *gin.Context) {
        // Validate content-type for POST/PUT requests
        if c.Request.Method == "POST" || c.Request.Method == "PUT" {
            contentType := c.GetHeader("Content-Type")
            if !strings.HasPrefix(contentType, "application/json") {
                c.JSON(http.StatusBadRequest, gin.H{
                    "error": "Content-Type must be application/json",
                })
                c.Abort()
                return
            }
        }
        
        // Check for suspicious patterns in URL
        if containsSuspiciousPatterns(c.Request.URL.Path) {
            c.JSON(http.StatusBadRequest, gin.H{
                "error": "Invalid request",
            })
            c.Abort()
            return
        }
        
        c.Next()
    }
}

// Check for suspicious patterns
func containsSuspiciousPatterns(input string) bool {
    suspiciousPatterns := []*regexp.Regexp{
        regexp.MustCompile(`(?i)(\<script[^>]*\>.*\<\/script\>)`),
        regexp.MustCompile(`(?i)(\<iframe[^>]*\>.*\<\/iframe\>)`),
        regexp.MustCompile(`(?i)(javascript:)`),
        regexp.MustCompile(`(?i)(vbscript:)`),
        regexp.MustCompile(`(?i)(onload|onerror|onclick)=`),
        regexp.MustCompile(`(\.\./|\.\.\\)`), // Directory traversal
        regexp.MustCompile(`(union|select|insert|update|delete|drop|create|alter)`, // SQL injection
    }
    
    for _, pattern := range suspiciousPatterns {
        if pattern.MatchString(input) {
            return true
        }
    }
    
    return false
}

// Request size limiter
func RequestSizeLimit(maxSize int64) gin.HandlerFunc {
    return func(c *gin.Context) {
        if c.Request.ContentLength > maxSize {
            c.JSON(http.StatusRequestEntityTooLarge, gin.H{
                "error": "Request body too large",
            })
            c.Abort()
            return
        }
        
        c.Request.Body = http.MaxBytesReader(c.Writer, c.Request.Body, maxSize)
        c.Next()
    }
}

// Request timeout middleware
func RequestTimeout(timeout time.Duration) gin.HandlerFunc {
    return gin.HandlerFunc(func(c *gin.Context) {
        ctx, cancel := context.WithTimeout(c.Request.Context(), timeout)
        defer cancel()
        
        c.Request = c.Request.WithContext(ctx)
        c.Next()
    })
}
```

---

## 🔒 Security Monitoring

### **Audit Logging**

**src/services/AuditService.js**
```javascript
const logger = require('../utils/logger');

class AuditService {
  constructor() {
    this.auditLogger = logger.createChild({ component: 'audit' });
  }

  // Log authentication events
  logAuthEvent(type, userId, details = {}) {
    this.auditLogger.info('Authentication event', {
      eventType: 'auth',
      authEventType: type,
      userId,
      timestamp: Date.now(),
      ...details
    });
  }

  // Log authorization events
  logAuthzEvent(userId, resource, action, result, details = {}) {
    this.auditLogger.info('Authorization event', {
      eventType: 'authz',
      userId,
      resource,
      action,
      result,
      timestamp: Date.now(),
      ...details
    });
  }

  // Log data access events
  logDataAccess(userId, resource, operation, details = {}) {
    this.auditLogger.info('Data access event', {
      eventType: 'data_access',
      userId,
      resource,
      operation,
      timestamp: Date.now(),
      ...details
    });
  }

  // Log security incidents
  logSecurityIncident(type, severity, details = {}) {
    this.auditLogger.warn('Security incident', {
      eventType: 'security_incident',
      incidentType: type,
      severity,
      timestamp: Date.now(),
      ...details
    });
  }

  // Log administrative actions
  logAdminAction(adminId, action, target, details = {}) {
    this.auditLogger.info('Administrative action', {
      eventType: 'admin_action',
      adminId,
      action,
      target,
      timestamp: Date.now(),
      ...details
    });
  }
}

module.exports = new AuditService();
```

---

## ✅ Implementation Checklist

- [ ] Multi-factor authentication implemented
- [ ] Role-based access control working
- [ ] Advanced rate limiting configured
- [ ] Input validation and sanitization active
- [ ] Security headers implemented
- [ ] Audit logging functional
- [ ] HTTPS/TLS configured
- [ ] File upload security enabled
- [ ] CSRF protection active
- [ ] Security monitoring alerts

---

## 🚀 Next Steps

Navigate to `09-load-testing/` to implement performance testing and optimization.

---

## 🎯 Key Takeaways

1. **Defense in depth** - Multiple security layers protect against different attack vectors
2. **Authentication ≠ Authorization** - Verify identity and permissions separately
3. **Input validation is crucial** - Never trust user input
4. **Rate limiting prevents abuse** - Protect against DoS and brute force attacks
5. **Security monitoring is essential** - Detect and respond to threats quickly
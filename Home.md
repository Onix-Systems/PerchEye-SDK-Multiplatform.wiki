<html>
<body>
<!--StartFragment--><html><head></head><body><h1>PerchEye SDK</h1>
<p>PerchEye is a cross-platform face recognition SDK that provides fast and accurate face detection, enrollment, and verification capabilities for mobile applications.</p>
<h2>Features</h2>
<ul>
<li><strong>Face Detection</strong> - Detect faces in images with high accuracy</li>
<li><strong>Face Enrollment</strong> - Create unique face templates for user registration</li>
<li><strong>Face Verification</strong> - Authenticate users by comparing faces against enrolled templates</li>
<li><strong>Cross-Platform</strong> - Support for Android, iOS, Flutter, and React Native</li>
<li><strong>Offline Processing</strong> - All operations work locally without internet connection</li>
<li><strong>High Performance</strong> - Optimized for mobile devices</li>
</ul>
<h2>Supported Platforms</h2>

Platform | Status | Version
-- | -- | --
Android | ✅ | API 21+
iOS | ✅ | iOS 11.0+
Flutter | ✅ | 2.0+
React Native | ✅ | 0.60+


<h2>Quick Start</h2>
<p>Choose your platform to get started:</p>
<ul>
<li><strong><a href="https://github.com/Onix-Systems/PerchEye-SDK-Multiplatform/wiki/Android-Integration">Android Integration</a></strong> - Setup and integration guide for Android apps</li>
<li><strong><a href="https://github.com/Onix-Systems/PerchEye-SDK-Multiplatform/wiki/iOS-Integration">iOS Integration</a></strong> - Setup and integration guide for iOS apps</li>
</ul>
<h2>Basic Workflow</h2>
<ol>
<li><strong>Initialize</strong> the SDK in your application</li>
<li><strong>Enroll</strong> a user's face to create a unique template</li>
<li><strong>Verify</strong> identity by comparing new images against enrolled templates</li>
</ol>
<pre><code>Image → Face Detection → Enrollment/Verification → Result
</code></pre>
<h2>Key Concepts</h2>
<ul>
<li><strong>Similarity Threshold</strong>: 0.8+ recommended for most applications</li>
<li><strong>Face Quality</strong>: Clear, well-lit, frontal face images work best</li>
<li><strong>Single Face</strong>: Only one face per image is supported</li>
<li><strong>Security</strong>: Face templates are stored as hashes, not actual images</li>
</ul>
<h2>Links</h2>
<ul>
<li><a href="https://github.com/Onix-Systems/PerchEye-SDK-Multiplatform">GitHub Repository</a></li>
<li><a href="https://onix-systems.github.io/PerchEye-SDK-Multiplatform/">Documentation</a></li>
<li><a href="https://github.com/Onix-Systems/PerchEye-SDK-Multiplatform">Download SDK</a></li>
</ul>
<h2>Getting Help</h2>
<p>If you encounter issues or have questions:</p>
<ol>
<li>Check the platform-specific integration guides</li>
<li>Review the troubleshooting sections</li>
<li>Open an issue on GitHub</li>
<li>Contact support team</li>
</ol>
<hr>
<p><strong>Latest Version</strong>: 1.0.3-4<br>
<strong>License</strong>: Commercial License</p></body></html><!--EndFragment-->
</body>
</html># PerchEye SDK

PerchEye is a cross-platform face recognition SDK that provides fast and accurate face detection, enrollment, and verification capabilities for mobile applications.

## Features

- **Face Detection** - Detect faces in images with high accuracy
- **Face Enrollment** - Create unique face templates for user registration
- **Face Verification** - Authenticate users by comparing faces against enrolled templates
- **Cross-Platform** - Support for Android, iOS, Flutter, and React Native
- **Offline Processing** - All operations work locally without internet connection
- **High Performance** - Optimized for mobile devices

## Supported Platforms

| Platform | Status | Version |
|----------|--------|---------|
| Android | ✅ | API 21+ |
| iOS | ✅ | iOS 11.0+ |
| Flutter | ✅ | 2.0+ |
| React Native | ✅ | 0.60+ |

## Quick Start

Choose your platform to get started:

- **[[Android Integration](https://github.com/Onix-Systems/PerchEye-SDK-Multiplatform/wiki/Android-Integration)](Android-Integration)** - Setup and integration guide for Android apps
- **[[iOS Integration](https://github.com/Onix-Systems/PerchEye-SDK-Multiplatform/wiki/iOS-Integration)](iOS-Integration)** - Setup and integration guide for iOS apps

## Basic Workflow

1. **Initialize** the SDK in your application
2. **Enroll** a user's face to create a unique template
3. **Verify** identity by comparing new images against enrolled templates

```
Image → Face Detection → Enrollment/Verification → Result
```

## Key Concepts

- **Similarity Threshold**: 0.8+ recommended for most applications
- **Face Quality**: Clear, well-lit, frontal face images work best
- **Single Face**: Only one face per image is supported
- **Security**: Face templates are stored as hashes, not actual images

## Links

- [[GitHub Repository](https://github.com/Onix-Systems/PerchEye-SDK-Multiplatform)](https://github.com/Onix-Systems/PerchEye-SDK-Multiplatform)
- [[Documentation](https://onix-systems.github.io/PerchEye-SDK-Multiplatform/)](https://onix-systems.github.io/PerchEye-SDK-Multiplatform/)
- [[Download SDK](https://github.com/Onix-Systems/PerchEye-SDK-Multiplatform/releases)](https://github.com/Onix-Systems/PerchEye-SDK-Multiplatform)

## Getting Help

If you encounter issues or have questions:

1. Check the platform-specific integration guides
2. Review the troubleshooting sections
3. Open an issue on GitHub
4. Contact support team

---

**Latest Version**: 1.0.3-4  
**License**: Commercial License
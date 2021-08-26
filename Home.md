# Neonmarker

Welcome to the neonmarker wiki!

Neonmarker addon, which colours History table entries based on tags.

The following code example shows how to add a Neonmarker colorMapping via JavaScript within ZAP using a stand alone script.

```javascript
extNeon = org.parosproxy.paros.control.Control.getSingleton().getExtensionLoader().getExtension(org.zaproxy.zap.extension.neonmarker.ExtensionNeonmarker.NAME);

// History items tagged “Comment” will be red
extNeon.addColorMapping("Comment", 0x990000);
```
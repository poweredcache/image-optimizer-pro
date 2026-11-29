=== Image Optimizer PRO - Optimize Images, Convert AVIF & WebP ===
Contributors:      poweredcache, m_uysl
Tags:              image optimizer, optimize images, webp, avif, image compression
Requires at least: 5.7
Tested up to:      7.2
Requires PHP:      7.2.5
Stable tag:        1.2
License:           GPLv2 or later
License URI:       http://www.gnu.org/licenses/gpl-2.0.html
Donate link:       https://poweredcache.com/donate/

Optimize and serve your images in AVIF or webp format on-the-fly, boosting site performance and decreasing load times with our network distribution.

== Description ==

**Image Optimizer Pro** is your ultimate solution to optimize images efficiently. Designed for WordPress users, it automatically converts and serves images in AVIF or webp format where the browser supports, ensuring faster load times and enhanced user experience.

= Key Features =

- __On-the-fly Image Optimization__: No need to manually convert each image. Image Optimizer Pro does it for you!

- __Serve in AVIF or WebP__: Utilize the latest image formats for faster loading and better performance.

- __Global Network Distribution__: Images are distributed on our extensive global network, ensuring they are served swiftly to your visitors, no matter where they are.

__Documentation__: [https://docs.poweredcache.com/image-optimization/](https://docs.poweredcache.com/image-optimization/)

**Please note**: This plugin requires an active license key for operation. Users can utilize their existing [Powered Cache Premium](https://poweredcache.com/pricing/) license key or purchase a standalone license at [Image Optimizer Pro Plans](https://poweredcache.com/pricing/image-optimizer/) page.

= Contributing & Bug Report =
Bug reports and pull requests are welcome on [Github](https://github.com/poweredcache/image-optimizer-pro/).

__If you like Image Optimizer PRO, then consider checking out our other projects:__

* <a href="https://handyplugins.co/magic-login-pro/" rel="friend">Magic Login Pro</a> – Easy, secure, and passwordless authentication for WordPress.
* <a href="https://handyplugins.co/sessionquota-pro/" rel="friend">SessionQuota Pro</a> – Limit concurrent sessions in WordPress.
* <a href="https://handyplugins.co/stream-integration-pro/" rel="friend">Stream Integration Pro</a> – Upload, sync, restore, and manage WordPress videos with Cloudflare Stream.
* <a href="https://handyplugins.co/easy-text-to-speech/" rel="friend">Easy Text-to-Speech</a> – Convert written content into high-quality synthesized speech for WordPress.
* <a href="https://handyplugins.co/handywriter/" rel="friend">Handywriter</a> – AI-powered writing assistant for WordPress.
* <a href="https://handyplugins.co/paddlepress-pro/" rel="friend">PaddlePress PRO</a> – Paddle plugin for WordPress.
* <a href="https://handyplugins.co/wp-accessibility-toolkit/" rel="friend">WP Accessibility Toolkit</a> – Tools to help make your WordPress site more accessible.
* <a href="https://poweredcache.com/" rel="friend">Powered Cache</a> – Caching and optimization for WordPress to help improve PageSpeed and Core Web Vitals.

== Privacy Policy and Third-Party Service Disclosure ==

Our plugin, **Image Optimizer Pro**, enhances website performance by optimizing and distributing images via a third-party service, [Powered Cache](https://poweredcache.com/).
This collaboration is essential for functionalities like on-the-fly image optimization and global network distribution.

In addition to optimizing images, our service includes verifying website addresses and license keys against our API endpoint. This verification is conducted to ensure that each website is eligible to use our services.

As part of these processes, standard visitor information, such as IP addresses, may be collected, and we ensure the protection of user privacy and data.

For detailed insights into how data is handled by Powered Cache, and to understand the terms under which the service operates, please review the following:
- [Privacy Policy](https://poweredcache.com/privacy/)
- [Terms of Service](https://poweredcache.com/tos/)


== Installation ==

= From within WordPress =
1. Visit 'Plugins > Add New'
2. Search for 'Image Optimizer Pro'
3. Activate Image Optimizer Pro and activate your license key.
4. That's it! Image Optimizer Pro will now automatically serve optimized images to your visitors.

= Manually =
1. Upload the `image-optimizer-pro` directory to the `/wp-content/plugins/` directory.
2. Activate the plugin through the 'Plugins' menu in WordPress.
3. Navigate to the settings page and activate your license.
4. That's it! Image Optimizer Pro will now automatically serve optimized images to your visitors.

== Frequently Asked Questions ==

= Do I need to manually convert my existing images? =
No, Image Optimizer Pro will automatically handle image conversion and distribution for you.

= How do I obtain a license key for Image Optimizer Pro? =
You can use your existing Powered Cache Premium license key. Alternatively, you can purchase a standalone license for Image Optimizer Pro at [Image Optimizer Pro Plans](https://poweredcache.com/pricing/image-optimizer/).

= Is there any additional cost for using the global network distribution? =
No, the global network distribution is included in the plugin at no extra charge. You can see the list of locations [here](https://poweredcache.com/features/image-optimizer/).

= Is it compatible with WordPress multisite =
Yes, it works with WordPress multisite, either as a network-activated plugin or on a per-site basis.

= Is it compatible with PHP 8+ =
Yes, it’s compatible with PHP 8+

== Screenshots ==
1. Simple settings. Just activate your license, and you are good to go.

== Changelog ==

= 1.2  (2026-11-29) =
- [Fixed] Media REST requests in the edit context could still receive optimized image URLs.
- [Fixed] PHP warnings when the license API returns an incomplete response.
- [Fixed] Missing spaces between sentences in the license status message.
- [Fixed] License expiry messages could not be translated.
- [Fixed] A missing post thumbnail URL was turned into an empty string.
- [Fixed] PHP 8.1+ deprecation notices for image URLs without a host.
- [Fixed] Typos in the Powered Cache Premium notice.
- [Improved] Settings can only be saved by users who can manage options.
- [Improved] The license notice is shown only to users who can manage the plugin settings.
- [Improved] Plugin settings are removed on uninstall.
- [Updated] Dependencies.
- [Tested] Compatibility with WordPress 7.2

= 1.1.3  (2026-08-19) =
- Minor tweaks and improvements.
- [Updated] Dependencies.
- [Tested] Compatibility with WordPress 7.1

= 1.1.2  (2025-11-23) =
- [Updated] Dependencies.
- [Tested] Compatibility with WordPress 6.9

= 1.1.1  (2025-04-14) =
- [Updated] Dependencies.
- [Tested] Compatibility with WordPress 6.8

= 1.1  (2024-07-16) =
- [Added] Cache purge feature.
- [Updated] Dependencies.
- [Tested] Compatibility with WordPress 6.6.

= 1.0.1  (2024-01-02) =
- Added option to prefer WebP format over AVIF.

= 1.0  (2023-12-31) =
- Initial release

== Upgrade notice ==

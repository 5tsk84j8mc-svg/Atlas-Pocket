ATLAS POCKET - PRIVATE PROTOTYPE

1. Create an Azure Maps account in the Azure portal.
2. Serve these files using HTTPS (for iPhone geolocation and PWA installation). For local computer testing, localhost works.
3. Open index.html through the hosted URL, enter your Azure Maps subscription key, and tap Connect.
4. On iPhone Safari: Share > Add to Home Screen.

SECURITY: This is for PRIVATE TESTING ONLY. Browser-based shared key authentication exposes the key in network traffic. Do not publish with your key or share a live keyed deployment. For public or long-term deployment, use a secure server-side token endpoint with Microsoft Entra or SAS and appropriate access restrictions. Set Azure cost alerts and usage limits.

This first version has road/satellite/night styles, location and local favourites. No search, routing or offline map tiles yet. The service worker caches only the app shell, not Azure map data.

Microsoft docs: https://learn.microsoft.com/en-us/azure/azure-maps/how-to-use-map-control
https://learn.microsoft.com/en-us/azure/azure-maps/authentication-best-practices

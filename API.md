# Initializing
Firstly, we need to initialize the API.
```java
CaptchaAPI api = new CaptchaAPI();
```
# Methods
After initializing the API, there are a few methods that you can use.

```java
public List<Captcha> getAvailableCaptchas() {
	return plugin.getCaptchas();
}

public Map<Player, String> getToVerify() {
	return plugin.getToVerify();
}

public List<OfflinePlayer> getVerified() {
	return plugin.getVerified();
}
```
# Events
There are specific events which you can use as well.

```java
@EventListener
public void onComplete(PlayerCompleteCaptchaEvent e) {
         Player p = e.getPlayer();
}

@EventListener
public void onFail(PlayerFailCaptchaEvent e) {
         Player p = e.getPlayer();
}
```
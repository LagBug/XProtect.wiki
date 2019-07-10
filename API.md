This plugin contains an API to let other developers extend its functionality.

# Usage
Firstly, we need to initialize the API.
```java
CaptchaAPI api = new CaptchaAPI();
```

Then, we can use any of the following methods:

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

Lastly, there are some events which you can use.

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
# Networking API

Cubigy has a networking API that utilizes `Packets`. If you are using mods to plug code into the game, then you need to implement new features on the client side **and** the server side.

Mod.java
```java
@Cubimod(id = "samplemod", name = "Sample Mod", authors = {"Somebody"}, description = "A sample mod")
public class Mod {

public Mod() {
  System.out.println("A mod by the amazing Auguste Rame and his friends!");
   Jukebox.songs.clear();
	}
	
	public void onUpdate(Graphics g) {
		
	}
	
}
```
Hello World is first program that anyone must develop to understand a new language or a new platform: in this tutorial will be explained how to write most simple Hello World Example with MarteEngine.

Hello World example take care to write a single (and boring) string on screen "Hello World", but also explain some core concepts of MarteEngine.
Now let's write some code:

'
package test;

import org.newdawn.slick.AppGameContainer;
import org.newdawn.slick.GameContainer;
import org.newdawn.slick.SlickException;
import org.newdawn.slick.state.StateBasedGame;

public class HelloWorldTest extends StateBasedGame {

	public HelloWorldTest(String title) {
		super(title);
	}

	@Override
	public void initStatesList(GameContainer container) throws SlickException {
		addState(new HelloWorld(1, container));
		
	}
	
	public static void main(String[] argv) {
		try {
			AppGameContainer container = new AppGameContainer(new HelloWorldTest(
					"Hello World Marte Engine"));
			container.setDisplayMode(800, 600, false);
			container.setTargetFrameRate(60);
			container.start();
		} catch (SlickException e) {
			e.printStackTrace();
		}
	}

}
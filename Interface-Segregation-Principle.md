# Intent/Definition
The _Interface Segregation Principle_ states that clients should not be forced to implement interfaces they don't use. Instead of one fat interface, many small interfaces are preferred based on groups of methods, each one serving one submodule
### Rules of Thumb?
* Don’t depend on things you don’t need. Interfaces containing methods that are not specific to it are called polluted or fat interfaces. We should avoid them.
* Many client-specific interfaces are better than one general-purpose interface. When we have non-cohesive interfaces, the ISP guides us to create multiple, smaller, cohesive interfaces.

# Interface Segregation Principle Example
## Bad Code Design
First, let's see "bad" design and implementation.

Below is an example which violates the _Interface Segregation Principle_.
Refer below steps to understand the source code and real world scenarios.

Step 1: Interface for media player to play video and audio
Step 2: VLC Media player implements Media player
Step 3 : Div Media player implements both VideoMediaPlayer,AudioMediaPlayer
Step 4: VLC Media player implements both Video Media Player and Audio Media Player.
Step 5: Now there is a need for launching new Winamp player to play audio, but playing video is not supported at this stage.
   Here, Winamp player is forced to depend upon interface members they do not use. In this case, playVideo() method is not required
### MediaPlayer.java
```java
public interface MediaPlayer {
    public void playAudio();
    public void playVideo();
}
```
### DivMediaPlayer.java
```java
public class DivMediaPlayer implements MediaPlayer {
    @Override
    public void playAudio() {
        System.out.println(" Playing audio ..........");
    }

    @Override
    public void playVideo() {
        System.out.println(" Playing video ..........");
    }
}
```
### VlcMediaPlayer.java
```java
public class VlcMediaPlayer implements MediaPlayer {
    @Override
    public void playAudio() {
        System.out.println(" Playing audio ..........");

    }

    @Override
    public void playVideo() {
        System.out.println(" Playing video ..........");

    }
}
```
### WinampMediaPlayer.java
```java
public class WinampMediaPlayer implements MediaPlayer {

    // Play video is not supported in Winamp player
    public void playVideo() {
        throw new VideoUnsupportedException();
    }

    @Override
    public void playAudio() {
        System.out.println("Playing audio ..............");

    }
}
```
## Good Code Design
Let's refactor the code to make "good" design using Interface Segregation Principle.
### Class diagram

Refer below steps to understand the source code and real world scenarios.

Step 1: Interface for playing video
Step 2: Interface for playing audio.
Step 3 : Div Media player implements both VideoMediaPlayer,AudioMediaPlayer
Step 4: VLC Media player implements both Video Media Player and Audio Media Player.
Step 5: Winamp Media player only implements Audio Media Player.
Here Winamp Media player only implements Audio Media Player as it supports.  

### AudioMediaPlayer.java
```java
public interface AudioMediaPlayer {
    public void playAudio();
}
```
### VideoMediaPlayer.java
```java
public interface VideoMediaPlayer {

    // Play video implementation
    public void playVideo();

}
```
### DivMediaPlayer.java
```java
public class DivMediaPlayer implements VideoMediaPlayer, AudioMediaPlayer {

    @Override
    public void playVideo() {
        System.out.println(" Playing video ..........");

    }

    @Override
    public void playAudio() {
        System.out.println(" Playing audio ..........");

    }
}
```
### VlcMediaPlayer.java
```java
public class VlcMediaPlayer implements VideoMediaPlayer, AudioMediaPlayer {

    @Override
    public void playVideo() {
        System.out.println(" Playing video ..........");

    }

    @Override
    public void playAudio() {
        System.out.println(" Playing audio ..........");

    }
}
```
WinampMediaPlayer.java
```java
public class WinampMediaPlayer implements AudioMediaPlayer {

    @Override
    public void playAudio() {
        System.out.println(" Playing audio........");

    }
}
```
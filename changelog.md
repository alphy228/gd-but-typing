# 1.0.0

What changed:
m_activeJumpKey: We now store the exact enumKeyCodes that finished the word.

handleKeyRelease: In the dispatcher, we added a check for when isKeyDown is false. If the key being released is our "active jump key," we call releaseButton.

Delayed pickNextWord: The mod now waits until you let go of the key before it switches to the next word. This prevents the "next" word's first letter from being instantly triggered if you were still holding the previous key.

UI Feedback: I added a small color change (setColor) to the label so you can visually see when the mod recognizes you are "holding" the jump.

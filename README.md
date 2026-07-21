function Reaction_Time_Improved() {
  const observer = new MutationObserver((mutationsList) => {
    for (const mutation of mutationsList) {
      if (mutation.type === 'attributes' && mutation.attributeName === 'class') {
        if (mutation.target.classList && mutation.target.classList.contains("view-go")) {
          triggerDelayedClick(mutation.target);
        }
      } else if (mutation.type === 'childList') {
        const goBtn = document.querySelector('.view-go');
        if (goBtn) {
          triggerDelayedClick(goBtn);
        }
      }
    }
  });

  // Track if a click event is currently queued/happening to prevent double-clicks
  let isClicking = false;

  function triggerDelayedClick(targetElement) {
    if (isClicking) return; // Block any secondary triggers while one is processing
    isClicking = true;

    // Generate a random delay between 130ms and 145ms
    const randomDelay = Math.floor(Math.random() * (145 - 130 + 1)) + 130;

    setTimeout(() => {
      const mouseDownEvent = new MouseEvent("mousedown", {
        bubbles: true,
        cancelable: true,
        view: window,
      });

      targetElement.dispatchEvent(mouseDownEvent);
      console.log(`Click performed with a delay of ${randomDelay}ms!`);

      // Reset the flag after the click is done so it can trigger on the next valid green screen
      isClicking = false;
    }, randomDelay);
  }

  // Observe the entire body for changes
  observer.observe(document.body, {
    attributes: true,
    subtree: true,
    childList: true,
    attributeFilter: ['class']
  });

  console.log("Reaction bot active! Waiting for green...");
}

// Ensure it only runs once if injected multiple times
if (!window.__reactionBotInjected) {
  window.__reactionBotInjected = true;
  Reaction_Time_Improved();
}

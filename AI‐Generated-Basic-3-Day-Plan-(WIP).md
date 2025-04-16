"Day 1"
<html><head></head><body>
Subteam | What to Do
-- | --
🃏 Card UI (Tanner, Luis) | Build <playing-card> Web Component with suit/rank properties and flip animation. Test it using a hardcoded card. Push it ASAP so Deck team can use it.
🎴 Deck Logic (Eric, Karim, Graydon) | Write a Deck class that builds 52 card objects (suit + rank). Work toward a <deck-of-cards> component that can dealCard(). Use placeholder card components for now.
🤖 Dealer Logic (Jonathan, Preity, Vishruth) | Outline game states: idle, playerTurn, dealerTurn, end. Write plain JS logic for hitting, standing, and calculating hand totals. Use dummy cards for now.
🎬 UX (Max, Ashton, Guthry) | Set up index.html layout: board area, buttons (Hit, Stand), chips/money area. Get localStorage working (even just console logs for now). Link to all subteams’ scripts.

</body></html>

"Day 2"
<html><head></head><body>
Subteam | What to Do
-- | --
🃏 Card UI | Polish flip animation and visual styling. Make sure it works with dynamic data.
🎴 Deck | Connect <deck-of-cards> to <playing-card>. Add shuffle and dealCard() that emits events or returns card data.
🤖 Dealer | Use real deck now. Implement game loop: player hits until stand or bust, then dealer draws. Handle win/loss logic.
🎬 UX | Wire up buttons: when “Hit” is clicked, deal a card and display it. Track money in localStorage and show simple score.

</body></html>

"Day 3"
<html><head></head><body>
Subteam | What to Do
-- | --
All | Test the app thoroughly: 21, busts, dealer wins, ties.
🎬 UX | Add very simple styling, maybe a card table background. Record demo video. Finalize index.html and polish.
All | Write SWOT analysis — assign each team 1 section: Strengths (Card UI), Weaknesses (Deck), Opportunities (Dealer), Threats (UX).
🎬 UX | Put final SWOT PDF in admin/adr/. Submit to Gradescope. Double check GitHub pushes.

</body></html>
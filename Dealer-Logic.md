### Specs
* Build the core blackjack gameplay
* Dealer AI
* Hit/stand rules
* Balance/money logic

### Members
* Jonathan
* Preity
* Vishruth

### Design
Notes: Deck should already be initialized by Deck Logic Team
1. Player bets some amount of money and presses the **play** button
2. Pull 2 cards for player and dealer
3. Player either presses the **hit** button or the **stand** button
   - If **hit**, draw a card
   - If **stand**, skip
4. Continue until player hits **stand**
5. Dealer **hits** or **stands**
   - If hand value < 17, **hit**
   - If hand value >= 17, **stand**
6. Compare cards
   - If one player has a higher hand card value, they win
   - If players have equal hand values, whoever has less cards wins
   - If both have the same cards, draw
7. Add/subtract money from players
8. Repeat bet screen until deck runs out or player loses
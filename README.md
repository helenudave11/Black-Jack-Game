"""CSE 019 — Single-Deck Blackjack Strategy Challenge.

STUDENTS: Edit only blackjack_policy() and optional helper functions above it.
The game engine, dealer rules, simulations, and CLI are provided for you.
Run: python blackjack_project.py
"""

from collections import Counter
import random


# ================ STUDENT WORK STARTS HERE ===============================
def is_soft_hand(player_hand):
  """Returns True if the hand has at least one Ace currently counted as 11."""
  if 11 not in player_hand:
    return False
  num_aces = player_hand.count(11)
  min_possible_total = sum(player_hand) - (10 * num_aces)
  return hand_total(player_hand) > min_possible_total


def calculate_bust_probability(player_hand, dealer_upcard):
  """Returns the exact probability (0.0 to 1.0) of busting on the next card."""
  current_total = hand_total(player_hand)

  # Soft hands and totals <= 11 cannot bust on a single draw
  if is_soft_hand(player_hand) or current_total <= 11:
    return 0.0

  # Single 52-card deck composition: four of each 2-9 and Ace (11), sixteen 10-point cards
  deck_counts = {
      2: 4,
      3: 4,
      4: 4,
      5: 4,
      6: 4,
      7: 4,
      8: 4,
      9: 4,
      10: 16,
      11: 4,
  }

  # Subtract all visible cards (player's hand + dealer's face-up card)
  for card in player_hand + [dealer_upcard]:
    if card in deck_counts and deck_counts[card] > 0:
      deck_counts[card] -= 1

  remaining_cards = sum(deck_counts.values())
  max_safe_draw = 21 - current_total

  bust_cards = 0
  for value, count in deck_counts.items():
    # An Ace (11) reduces to 1 if needed, so it only busts if current_total == 21
    effective_value = 1 if value == 11 else value
    if effective_value > max_safe_draw:
      bust_cards += count

  return bust_cards / remaining_cards


def blackjack_policy(player_hand, dealer_upcard):
  """Choose 'hit' or 'stand' using only visible information.

  player_hand: list of integers, e.g. [10, 6] or [11, 7] (Ace=11)
  dealer_upcard: integer, e.g. 7 (Ace=11)
  """
  total = hand_total(player_hand)
  soft = is_soft_hand(player_hand)
  bust_prob = calculate_bust_probability(player_hand, dealer_upcard)

  # 1. Zero-risk hands: always hit when bust probability is 0% and total <= 17
  if bust_prob == 0.0 and total <= 17:
    return "hit"

  # 2. Soft totals (18 or higher): Ace is still flexible (counted as 11)
  if soft:
    if total >= 19:
      return "stand"
    if total == 18:
      # Stand against weak/medium dealer upcards (2-8), hit against strong (9, 10, A)
      if dealer_upcard in (9, 10, 11):
        return "hit"
      return "stand"

  # 3. Hard 17 or higher: high bust risk (>= 61%) and competitive total
  if total >= 17:
    return "stand"

  # 4. Stiff hard hands (12-16): weigh player bust risk vs. dealer bust risk & strength
  dealer_is_weak = 2 <= dealer_upcard <= 6
  if dealer_is_weak:
    # On hard 12 vs 2 or 3, bust risk is ~31% (only 10s bust) and dealer bust risk is lower
    if total == 12 and dealer_upcard in (2, 3):
      return "hit"
    # Otherwise (12 vs 4-6, or 13-16 vs 2-6), let the dealer take the risk of busting
    return "stand"

  # Dealer shows 7, 8, 9, 10, or Ace (strong upcard: dealer likely finishes with 17-20)
  return "hit"


# ================ STUDENT WORK ENDS HERE =================================
# The following is instructor-provided infrastructure: do not modify.
SUITS = ("♠", "♥", "♦", "♣")
RANKS = ("A", "2", "3", "4", "5", "6", "7", "8", "9", "10", "J", "Q", "K")


def card_value(card):
  rank, _ = card
  return 11 if rank == "A" else 10 if rank in ("J", "Q", "K") else int(rank)


def hand_total(hand):
  """Best total <=21 if possible; aces count as 1 or 11."""
  total = sum(hand)
  aces = hand.count(11)
  while total > 21 and aces > 0:
    total -= 10
    aces -= 1
  return total


def _make_deck(rng):
  deck = [(r, s) for s in SUITS for r in RANKS]
  rng.shuffle(deck)
  return deck


def _render(cards):
  return " ".join(f"[{r}{s}]" for r, s in cards)


def dealer_policy(dealer_hand):
  """House always hits below 17 and stands on 17 or higher (soft 17 too)."""
  return "hit" if hand_total(dealer_hand) < 17 else "stand"


def play_round(policy, rng, show=False):
  """Play one independently shuffled single-deck round. Returns -1, 0, or +1."""
  deck = _make_deck(rng)
  # Deal alternately: player, dealer, player, dealer (last dealer card hidden).
  p_cards = [deck.pop()]
  d_cards = [deck.pop()]
  p_cards.append(deck.pop())
  d_cards.append(deck.pop())
  if show:
    print(
        "\nPLAYER:",
        _render(p_cards),
        "total:",
        hand_total([card_value(c) for c in p_cards]),
    )
    print("DEALER:", _render(d_cards[:1]), "[hidden]")
  # We deliberately use simplified rules: no natural-blackjack payout/early finish.
  while hand_total([card_value(c) for c in p_cards]) < 21:
    p_vals = [card_value(c) for c in p_cards]
    action = policy(p_vals[:], card_value(d_cards[0]))
    if action not in ("hit", "stand"):
      raise ValueError(f"Policy must return 'hit' or 'stand', got {action!r}")
    if show:
      print("PLAYER chooses:", action.upper())
    if action == "stand":
      break
    if not deck:
      break
    p_cards.append(deck.pop())
    if show:
      print(
          "PLAYER:",
          _render(p_cards),
          "total:",
          hand_total([card_value(c) for c in p_cards]),
      )
  p_total = hand_total([card_value(c) for c in p_cards])
  if p_total > 21:
    if show:
      print("PLAYER busts. LOSS (-1)")
    return -1
  if show:
    print("DEALER reveals:", _render(d_cards))
  while dealer_policy([card_value(c) for c in d_cards]) == "hit" and deck:
    d_cards.append(deck.pop())
    if show:
      print("DEALER draws:", _render(d_cards))
  d_total = hand_total([card_value(c) for c in d_cards])
  result = (
      1
      if d_total > 21 or p_total > d_total
      else (-1 if p_total < d_total else 0)
  )
  if show:
    labels = {1: "WIN (+1)", -1: "LOSS (-1)", 0: "PUSH (0)"}
    print(f"Final totals: player={p_total}, dealer={d_total}. {labels[result]}")
  return result


def simulate(policy, rounds=1000, seed=2026):
  """Return counts and performance from reproducible independent rounds."""
  if not isinstance(rounds, int) or rounds < 1:
    raise ValueError("rounds must be a positive integer")
  rng = random.Random(seed)
  outcomes = Counter(play_round(policy, rng) for _ in range(rounds))
  wins, losses, pushes = outcomes[1], outcomes[-1], outcomes[0]
  return {
      "rounds": rounds,
      "wins": wins,
      "losses": losses,
      "pushes": pushes,
      "win_rate": wins / rounds,
      "avg_reward": (wins - losses) / rounds,
  }


def print_results(label, result):
  print(f"\n{label} ({result['rounds']:,} rounds)")
  print(
      f" Wins: {result['wins']}, Losses: {result['losses']}, Pushes:"
      f" {result['pushes']}"
  )
  print(f" Win rate: {result['win_rate']:.1%} (wins / all rounds)")
  print(
      f" Mean reward: {result['avg_reward']:+.3f} (+1 win / -1 loss / 0 push)"
  )


def main():
  print("CSE 019 — Blackjack Strategy Challenge")
  print("\nEXAMPLE ROUND (your policy)")
  play_round(blackjack_policy, random.Random(42), show=True)
  print_results("YOUR POLICY", simulate(blackjack_policy))
  print_results("STARTER POLICY", simulate(starter_policy))


def starter_policy(player_hand, dealer_upcard):
  """Instructor baseline: no dealer awareness, hits below 17."""
  return "hit" if hand_total(player_hand) < 17 else "stand"


if __name__ == "__main__":
  main()

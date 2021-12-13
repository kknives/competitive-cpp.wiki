The main idea for this one is making the algorithm perform better than O(n²), as the constraints are about n ≈ 10⁴.

### Key idea #1: Start calculating from the end
```cpp
    std::string w_moves(player_count, '?');
    w_moves[player_count - 1] = moves[player_count - 1];
    for (int i = moves.size() - 2; i >= 0; i--) {
```
### Key idea #2: Realising that every Winner is dependent upon a previous Winner

```cpp
        if (w_moves[j] != '?') {
          play = w_moves[j];
          break;
        }
      }
      w_moves[i] = play;
```
An example: For SSPR, w(1) = w(2), and remember, we are calculating winners from the back, right?

---
I hope I have given you a useful hint or two for this problem. Have fun!
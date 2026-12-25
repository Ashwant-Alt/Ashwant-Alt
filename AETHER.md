[← Back to Ashwant’s profile](https://github.com/Ashwant-Alt)

# AETHER OS

## Can you bring back two zeros without losing a delivery?

Imagine you’re reviewing a delivery report. Yesterday, warehouse `W2` recorded **20 loads** for zone `007`. This morning a converter dropped the leading zeros. A colleague then logged one more delivery.

| Record | Zone code | Loads |
| :-- | :-- | --: |
| Yesterday | `007` | 20 |
| Today | `7` | 21 |

The warehouse uses three-digit codes for this zone. **Which change would you approve?** Open an option to see the result.

<details>
<summary>Restore yesterday’s entire record</summary>

You get `007` back, but the count rolls back to **20**. The newest delivery disappears.

</details>

<details>
<summary>Keep today’s record as it is</summary>

You keep **21** loads. The code is still `7`. All three programs can read that value, even though the warehouse expects `007`.

</details>

<details>
<summary>Restore just the zone code</summary>

**You kept both values that matter.** The code comes from yesterday and the count comes from today.

| ID | Zone code | Loads |
| :-- | :-- | --: |
| W2 | `007` | 21 |

AETHER saves the repair as a new revision. You can still inspect both earlier versions.

</details>

## How I built the check

AETHER is an experimental Linux system built with Go and tested in QEMU. For this repair, it compares two versions of the same table, looks for missing leading zeros and shows the proposed edits for review. A person decides whether the change was intentional.

After approval, three programs read the repaired row in different formats. AETHER checks what each program actually received. A file can open successfully and still contain the wrong code.

*This walkthrough uses a sample record from the project. The development build and source code are private.*

[Visit my portfolio](https://ashwant-after-dark.workspace-313290.chatgpt.site) &nbsp;·&nbsp; [More projects](https://github.com/Ashwant-Alt)

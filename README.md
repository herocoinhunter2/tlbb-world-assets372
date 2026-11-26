# tlbb-world-assets

This Git working tree contains the extracted XTLBB test runtime archives for terrain brushes, visual effects, scenes and sound. Each directory under `contents/` corresponds to one AXP archive and includes the tool-generated `.axp_export_manifest.json`, which maps extracted files to original record numbers and hashes. Keep each manifest alongside its contents. Game AXP archives are not stored here.

| Base archive | Extracted records | Base SHA-256 |
| --- | ---: | --- |
| Brushes.axp | 1572 | `aaea2e7bd1603b91de9fb368369abad3849ec8d31cc21316f95f77ee60a08203` |
| Effect.axp | 7 | `6f08625a0f7fe0cf2283ec58a2c2705ecb921dfcd213e3de780f38e493a69b7b` |
| Scene.axp | 11729 | `0a9278dd80f6fe5b1c0a2132179c7dac0ec81f397ffbaeee138c4cb06160f679` |
| Scene2.axp | 2958 | `af8b8255330d1f9a4391679d41eb84117fdee048f9295501a3848338d056f255` |
| Sound.axp | 2085 | `9afb4b6cc7b4b7dd0004a72b6e81954613340d699d39394564fce6975fae6980` |

The verified bases are centralized in `Client-VM-Test/Baselines`. Verify the exact SHA-256 before repacking; the tool applies edits to the matching base archive and does not reconstruct an AXP solely from this folder. The extraction wrote 18,351 records (3,891,315,242 bytes), with zero reported extraction errors, skipped records or decode failures. Twelve records lack recovered names and may be metadata or resources; inspect generated names before treating the extracted tree as a complete representation. See `extraction-report.json` for per-archive details.

## Edit and repack

1. Run the retained tool described in `cpp_tlbb_client/Research/AXP/README.md`; keep the matching base AXP outside this repository.
2. Edit files under the appropriate `contents/<archive-name>/` folder. Preserve file formats and original encoding. `.gitattributes` disables Git line-ending conversion.
3. Select the exact corresponding base archive and that one archive folder in the folder repacker. Output to a separate path outside this repository. Review changed, unmatched and skipped entries; do not automatically add unmatched entries without inspection. Use append mode for growing entries.
4. Verify the output with the client reader and in the actual client before staging. Commit source asset edits and their export manifest; generated `.axp` files are ignored.

## Experiment

On 26 November 2026 one existing entry in each archive was temporarily modified, detected through the complete folder scan, repacked, and checked by the tool using sampled archive verification. The client C++ reader opened each edited entry by its original name and returned the expected bytes. The selected Scene2 entry uses encoding algorithm 25; it was decoded successfully by the client reader after repacking. Every scan found exactly one change and no unmatched or skipped files. Temporary changes and generated archives were removed.

These tests verify archive mapping and reading of the selected entries only. The marker bytes were test data: the files were not tested in the scene renderer, effects system or audio player, and no in-game behavior is established. See `experiment-report.json` for the selected names, checksums and results. Model and Material archives are separate dependencies and are not included here.

# OpenDMR: ascolto C4FM VW (full rate)

Base: va3bpf/OpenDMR ramo `develop`, commit 4798097. Il nostro commit è e9357c9, sul ramo locale `feature/ysf-vw-rx`.

## File

| File | A cosa serve |
|---|---|
| `opendmr_vw_test.bin` | da scrivere con `fw_update.py` mentre la radio usa già OpenDMR |
| `opendmr_vw_test_BFUV32.bin` | da scrivere nel modo di aggiornamento originale (PTT+SK1) |
| `0001-YSF-play-Voice-FR-VW-calls-310.patch` | la modifica, da applicare con `git am` |

## Prova sulla radio

1. Prima di tutto fai il backup completo delle due flash SPI (docs/installation.md, sezione 2).
2. Scrivi il firmware, per esempio con `python tools/debug/fw_update.py opendmr_vw_test.bin --port COM6`.
3. Prova VW: canale YSF su un ripetitore o un hotspot in VW, oppure una radio Yaesu in modo VW. Devi sentire l'audio e vedere "VW" nel pannello QSO.
4. Prove di regressione:
   * YSF DN in ricezione e trasmissione;
   * una chiamata DMR, per verificare il vocoder AMBE dopo una chiamata VW;
   * P25, se puoi, per verificare l'overlay IMBE condiviso.
5. Annota il modello Yaesu o il ripetitore usato e com'era l'audio.

## Commento da lasciare sulla issue #310 (inglese)

La issue #310 ("YSF no audio") chiede proprio il VW. Il maintainer ha scritto che il VW è previsto ma non subito. La regola del loro CONTRIBUTING è concordare prima, quindi si propone lì:

> Hi, I have a working implementation of VW receive and would like to offer it as a PR to `develop`.
>
> How it works: a VW frame's five voice channels are P25 Phase 1 IMBE frames (same FEC, scrambling and interleave), so the YSF receiver hands them to the existing IMBE decoder. The decoder is loaded from the P25 overlay only up to its own state, into a new `.ysf_vw_bss` section that overlaps the P25 RAM: neither the YSF receiver's nor P25's RAM margin shrinks (linker asserts added). The sub-header frame (FN 0, FT 1), which only carries VCH 3 and 4, is muted. DN is unchanged. VW is receive only.
>
> Tested on the PC with an FTM-400D VW recording: 240 frames, 1185 IMBE frames decoded with no bit corrected; the DN recording decodes byte for byte as before. `make clean && make` has no new warnings, the pytest suite passes, manuals (en and zh) are updated. On air test on a DM-32UV: [results].
>
> Would you take it as a PR?

## Testo della PR (inglese)

Titolo: `YSF: play Voice FR (VW) calls (#310)`

> Closes #310.
>
> **What**: YSF calls in Voice FR (VW) mode are now played. A VW frame's five voice channels are P25 Phase 1 IMBE frames; the YSF receiver extracts them (`ysf_vw_voice_get()`) and `ysf_radio.c` plays them through the IMBE decoder.
>
> **Memory**: `overlay_imbe_dec_use()` loads the P25 overlay only up to the decoder's state (`__p25_dec_bss_end`); the decoder's state for YSF lives in `.ysf_vw_bss`, which overlaps P25's RAM. A linker assert keeps it below `.ysf_rx`. YSF's and P25's RAM margins are unchanged. AMBE is loaded back at the end of the call or when a DN frame comes in.
>
> **Limits**: receive only. The sub-header frame is muted (it carries VCH 3 and 4 only).
>
> **Tests**:
> * PC: FTM-400D VW recording, 240 frames, 1185 IMBE frames with 0 bits corrected (`ysf_test vw`); DN recording output identical to before.
> * `make clean && make`: no new warnings; pytest: 33 passed.
> * On air (DM-32UV): [results].
>
> Docs: manual.en.md, manual.md, ysf/README.md.

## Come pubblicare

1. Su GitHub apri va3bpf/OpenDMR e premi Fork: nasce netrace/OpenDMR.
2. Dimmelo: lo collego alla sessione, faccio il push del ramo `feature/ysf-vw-rx` e, dopo la tua prova e la risposta sulla issue, apro la PR verso `develop`.

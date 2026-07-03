# Printer.cfg – Eryone Thinker SE (Klipper)

Configurazione Klipper personalizzata per stampante 3D **Eryone Thinker SE**, con probe BLTouch, sensore filo (runout), macro G-code personalizzate e supporto per input shaper (ADXL345).

## Note

- Il `runout_sensor` è collegato al pin `PB4` (invertito) e mette in pausa automaticamente la stampa in caso di esaurimento filamento.
- Il pressure advance (`0.54`) è calibrato per uno specifico filamento/ugello: ricalibra se cambi materiale o ugello con `TUNING_TOWER` o test manuali.
- I limiti di posizione (`position_min: -5`) su X e Y sono impostati per compensare l'offset del BLTouch.

## Sicurezza

Prima di stampare, verifica sempre:
- Corretto offset X/Y/Z del BLTouch per il tuo setup
- Temperature massime coerenti con hotend e piatto installati
- Percorsi filesystem (`virtual_sdcard`, seriali MCU) aggiornati al tuo sistema
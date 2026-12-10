# GS1-128, SSCC-18, Amazon FBA & Zebra ZPL Production Checklist

A field-tested pre-flight checklist for warehouse engineers, 3PL operators, and ERP developers generating GS1-128 barcodes, SSCC-18 pallet/carton labels, Amazon FBA box/FNSKU labels, and raw Zebra ZPL files.

Never upload sensitive customer ship-to addresses, ASN manifests, or supplier GS1 prefixes to third-party servers just to verify a check digit or render a thermal label. You can lint SSCC-18/GTIN Mod-10 check digits, preview `10` CSV rows, and inspect `Zebra .zpl` or `300-DPI` vector layouts locally in browser RAM at **[audit.intellifin.org/gs1](https://audit.intellifin.org/gs1/?utm_source=github&utm_medium=checklist)** (zero bytes uploaded, verifiable in browser DevTools).

---

## 1. SSCC-18 (`(00)`) & GTIN-14 (`(01)`) Mod-10 Check Digit

Every `18`-digit SSCC (`00`) and `14`-digit GTIN (`01`) ends with a mandatory GS1 Mod-10 check digit. A single off-by-one digit triggers an instant chargeback at Walmart, Target, or Amazon receiving docks.

- [ ] **Length before check digit:** SSCC-18 has `17` data digits (1 extension digit `0-9` + GS1 Company Prefix + serial reference) plus `1` check digit (`18` total). GTIN-14 has `13` data digits plus `1` check digit (`14` total).
- [ ] **Right-to-left `3-1` weighting:** Starting from the rightmost data digit (position 17 for SSCC, position 13 for GTIN) moving left, multiply alternating digits by `3`, `1`, `3`, `1`...
- [ ] **Check digit formula:**
  ```text
  sum = d_right1 * 3 + d_right2 * 1 + d_right3 * 3 + ...
  check_digit = (10 - (sum % 10)) % 10
  ```
- [ ] **No serial reuse within 12 months:** GS1 requires each SSCC-18 serial number to remain globally unique for at least `12` months from shipment date (never reset carton sequences to `0000001` on Monday morning if your prefix/serial width is short).

Reference Mod-10 verifier in Node.js:

```js
export function gs1Mod10CheckDigit(dataDigits) {
  if (!/^\d+$/.test(dataDigits)) throw new Error("Digits only");
  let sum = 0;
  for (let i = 0; i < dataDigits.length; i++) {
    const digit = Number(dataDigits[dataDigits.length - 1 - i]);
    sum += digit * (i % 2 === 0 ? 3 : 1);
  }
  return (10 - (sum % 10)) % 10;
}
```

---

## 2. GS1-128 Application Identifiers & `FNC1` (`>8`) Rules

GS1-128 is **not** plain Code 128. Scanners identify a GS1-128 symbol specifically by the leading **`FNC1`** function character right after the Start Code.

| App ID | Description | Format | Fixed Length? | Requires `FNC1` Separator After Value if Not Last? |
|---|---|---|---|---|
| `00` | SSCC-18 (Serial Shipping Container Code) | `N18` | Yes (`18`) | No |
| `01` | GTIN-14 | `N14` | Yes (`14`) | No |
| `02` | GTIN of Contained Trade Items | `N14` | Yes (`14`) | No |
| `10` | Batch / Lot Number | `X..20` | No (`1-20`) | **Yes (`>8`)** |
| `11` | Production Date (`YYMMDD`) | `N6` | Yes (`6`) | No |
| `15` | Best Before Date (`YYMMDD`) | `N6` | Yes (`6`) | No |
| `17` | Expiration Date (`YYMMDD`) | `N6` | Yes (`6`) | No |
| `21` | Serial Number | `X..20` | No (`1-20`) | **Yes (`>8`)** |
| `37` | Count of Trade Items | `N..8` | No (`1-8`) | **Yes (`>8`)** |
| `400` | Customer PO Number | `X..30` | No (`1-30`) | **Yes (`>8`)** |
| `410` | Ship-To GLN | `N13` | Yes (`13`) | No |
| `420` | Ship-To Postal Code (Single Country) | `X..20` | No (`1-20`) | **Yes (`>8`)** |

**Common GS1-128 Encoding Traps:**
- [ ] **Missing leading `FNC1`:** In Zebra ZPL `^BC`, `^FD>;>800...` puts the printer in Subset C (`>;`) and emits `FNC1` (`>8`) as the first character. Without `>8`, handhelds decode it as generic Code 128 and WMS receivers reject the ASN scan.
- [ ] **Missing separator `FNC1` after variable-length fields:** If you concatenate `(10)LOT42` and `(17)271231` in one barcode, you **must** place `>8` after `LOT42` (`10LOT42>817271231`), or put the fixed-length identifier first (`1727123110LOT42` needs no middle separator!).
- [ ] **Parentheses in barcode payload:** Human-readable text prints `(00) 0 0614141 ...`, **never** encode `(` or `)` inside the `^BC` barcode data string itself.
- [ ] **Odd digit count in Subset C:** ZPL `>;` pairs digits two at a time. When switching from Subset C to Subset B for alphanumeric identifiers (`10`, `21`, `400`) or an odd-length tail, use `>6` (Code B) or `>5` (Code C) explicitly, or test the rendered label with a physical 1D/2D scanner.

---

## 3. Zebra ZPL `4x6` Thermal Label Pre-Flight (`203 DPI` vs `300 DPI`)

A ZPL template authored for `203 DPI` prints at roughly two-thirds size if sent unchanged to a `300 DPI` Zebra ZT411/ZD621 head.

- [ ] **Lock target printer DPI before calculating coordinates:**
  - `203 DPI` (`8 dots/mm`): `4" x 6"` = **`^PW812`** x **`^LL1218`**
  - `300 DPI` (`12 dots/mm`): `4" x 6"` = **`^PW1200`** x **`^LL1800`**
- [ ] **Verify X-dimension (`^BYw,r,h`) module width:**
  - For GS1-128 outer carton / SSCC-18 labels scanned at `0.5m - 1.5m`, keep the narrow bar width (`w`) between `0.020"` and `0.040"` (`3` to `5` dots at `203 DPI`, `5` to `8` dots at `300 DPI`).
  - Keep barcode height (`h`) at least **`1.25 inches`** (`~254` dots at `203 DPI`, `~375` dots at `300 DPI`) for SSCC-18 pallet labels.
- [ ] **Quiet Zone check (`>= 10X` or `0.25"`):** Leave at least `10` times the narrow bar width (minimum `0.25 in` / `51 dots` at `203 DPI`) of clean white margin on **both** left and right edges of every barcode. Never place `^GB` border boxes closer than `50` dots to a barcode edge.
- [ ] **Disable automatic print-width shrinking:** Keep `^BY` wide enough and avoid `^BCo` bar widths below `2` dots (`1` dot bars bleed shut on coated direct-thermal stock).
- [ ] **Set `^CI28` for UTF-8:** Add `^CI28` after `^XA` if consignee names contain accented characters (`e`, `u`, `n`, etc.).
- [ ] **Calibrate Darkness (`^MD` / `~SD`) & Speed (`^PR`):** Avoid cranking darkness above `20` on direct thermal stock; over-burned bars swell and fail ANSI/ISO Grade C (`1.5`) verification.

---

## 4. Amazon FBA Carton, Pallet & Avery `5160` FNSKU Checklist

- [ ] **FBA Box ID Format:** Each box label pairs the Shipment ID + sequence (for example `FBA17ABC1234U000001`) in Code 128, printed clearly on a flat side of the carton away from packing tape and seam flaps.
- [ ] **Never tape over thermal labels:** Clear polypropylene packing tape reflects laser scanners and degrades direct-thermal ink within days under warehouse heat.
- [ ] **FNSKU (`X00...` / `B00...`) Item Labels:**
  - Size between `1" x 2"` and `2" x 3"` (US Letter `Avery 5160` 30-up = `1" x 2-5/8"`, `3` columns x `10` rows, `0.5"` top/bottom margin, `0.1875"` left/right margin, `0.125"` horizontal pitch gutter).
  - Print PDFs at **`100% / Actual Size`** (never "Fit to Printable Area", which shifts rows 9 and 10 out of alignment).
  - Include FNSKU barcode, exact FNSKU string, short product title, and item condition (`New`).
- [ ] **Mixed-SKU vs Single-SKU Cartons:** If a carton holds multiple SKUs, verify every inner unit carries its own scannable FNSKU (not just manufacturer UPC unless explicitly enrolled in virtual tracking).

---

## 5. Retail ASN / 3PL Dock Compliance (Walmart, Target, Home Depot)

- [ ] **4-Zone Layout Standard (GS1 US Logistics Label):**
  1. **Top Row:** Ship From (left) and Ship To + Postal Barcode `(420)` (right).
  2. **Middle Row:** Carrier (`SCAC`), Bill of Lading (`BOL`), Pro Number, and `PO #` / `Dept` / `Carton X of Y`.
  3. **Upper-Bottom / Item Zone:** Store # `(91)` or GTIN / Case Count `(37)` if required by trading partner routing guide.
  4. **Bottom Zone (Full Width):** **`SSCC-18 (00)`** barcode with human-readable grouped digits `(00) 0 0614141 123456789 0` below the bars.
- [ ] **EDI 856 ASN Parity:** The `MAN*GM*00...` segment in your EDI `856` Advance Ship Notice must match the printed `(00)` SSCC-18 on the physical carton `1:1`.
- [ ] **Archive a Verification Manifest CSV:** Log `shipment_id, carton_seq, sscc18, check_digit_ok, po_number, postal_420, zpl_dpi, printed_at` per batch so receiving disputes can be audited in seconds.

---

## 6. Quick Local Verification Commands

Check SSCC-18 length and Mod-10 check digits in a CSV column (assuming column 1 is 18-digit SSCC):

```bash
python3 -c '
import csv, sys
def ok(s):
    if len(s) != 18 or not s.isdigit(): return False
    tot = sum(int(s[16-i])*(3 if i%2==0 else 1) for i in range(17))
    return (10 - tot % 10) % 10 == int(s[17])
for i, row in enumerate(csv.reader(open(sys.argv[1])), 1):
    if i > 1 and not ok(row[0].strip()):
        print(f"Row {i} invalid SSCC-18: {row[0]}")
' manifest.csv
```

Check ZPL label dimensions (`^PW` / `^LL`) in `.zpl` output:

```bash
grep -E '\^(PW|LL|BY|BC|FD)' samples/sscc18_zebra_4x6_203dpi.zpl
```

---

## Live Browser Workbench (Zero Upload)

Validate SSCC-18/GTIN Mod-10 check digits, inspect FNC1 identifier sequences, preview `Avery 5160` and `4x6` layouts, and generate raw Zebra `.zpl` or `300-DPI` vector SVG/PDF locally in your browser at **[https://audit.intellifin.org/gs1/](https://audit.intellifin.org/gs1/?utm_source=github&utm_medium=checklist)**.

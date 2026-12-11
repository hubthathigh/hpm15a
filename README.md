# hpm15a
print under linux with hp m15a printer


```


sudo apt install ghostscript
sudo modprobe usblp

//sudo usermod -aG lp $USER   der user der benutzt wird neuanmeldung erforderlich rr
sudo usermod -aG lp debian

// energiesparmodus cat soll on ausgeben muss nicht sein aber mal backup hier
lsusb -t
sudo sh -c 'echo on > /sys/bus/usb/devices/1-8/power/control; echo -1 > /sys/bus/usb/devices/1-8/power/autosuspend_delay_ms'
cat /sys/bus/usb/devices/1-8/power/control
//
// ipp-usb blockt das geraet und muss aus
sudo systemctl stop ipp-usb
sudo systemctl mask --now ipp-usb

lsmod | grep usblp
usblp                  32768  0
sudo modprobe usblp

//schauen ob 2 noch stimt ansonsten im script anpassen
ls -l /dev/usb/lp*

// W, H, DPI = 4961, 7016, 600   # A4 @ 600 dpi und media-size-name: iso_a4_210x297mm ... papier anpassen falls noetig



//python3 m15aprint.py file_221126.pdf
```

```python

#!/usr/bin/env python3
"""PDF -> PCLm (Windows-HP-Format) -> HP LaserJet M14-M17 (M15a).

Benutzung:  m15aprint.py datei.pdf [--device /dev/usb/lp0] [--out nur_datei.pclm]
Braucht:    ghostscript (gs), Python 3 ohne weitere Pakete.
"""
import glob, os, re, subprocess, sys, tempfile, time, zlib

W, H, DPI = 4961, 7016, 600      # A4 bei 600 dpi, wie im Windows-Job
STRIP = 128

TICKET = (
    "%============= Job Ticket =============\n"
    "%  PCLmS-Job-Ticket\n"
    "%      job-ticket-version: 0.1\n"
    "%      epcl-version: 1.01\n"
    "%    JobSection\n"
    "%      job-id: {jobid}\n"
    "%      job-start-time: {start}\n"
    "%    MediaHandlingSection\n"
    "%      media-size-name: iso_a4_210x297mm\n"
    "%      media-type: auto\n"
    "%      media-source: tray_1\n"
    "%      sides: one-sided\n"
    "%      output-bin: top_output\n"
    "%    RenderingSection\n"
    "%      pclm-compression-method: FLATE\n"
    "%      strip-height: 128\n"
    "%      print-color-mode: process-monochrome\n"
    "%      print-rendering-intent: none\n"
    "%      print-quality: 1\n"
    "%      printer-resolution: 600\n"
    "%      orientation-requested: portrait\n"
    "%      copies: 1\n"
    "%      pclm-raster-back-side: Manual-tumble\n"
    "%      margins-pre-applied: TRUE\n"
    "%  PCLmS-Job-Ticket-End\n"
)


def build_pclm(gray, jobid=1, start=None):
    """gray: bytes, W*H Graustufen (255 = weiss). Gibt PCLm-Datei als bytes."""
    assert len(gray) == W * H
    t = time.localtime()
    start = start or "%d-%02d-%02d,%d:%d:%d.9,+1:0" % (
        t.tm_year, t.tm_mon, t.tm_mday, t.tm_hour, t.tm_min, t.tm_sec)
    out = bytearray()
    offs = {}

    def put(b):
        out.extend(b if isinstance(b, bytes) else b.encode("latin1"))

    put("%PDF-1.7\n%PCLm 1.0\n%  genPCLm (Ver: 0.930000)\n")
    put(TICKET.format(jobid=jobid, start=start))

    strips = []
    y = 0
    while y < H:
        h = min(STRIP, H - y)
        strips.append((y, h))
        y += h
    n = len(strips)

    # Seitenobjekt
    put("%============= PCLm: FileBody: Object 3 - page object\n")
    offs[3] = len(out)
    res = "".join("/Image%d %d 0 R\n" % (k, 5 + 2 * k) for k in range(n))
    put("3 0 obj\n<<\n/Type /Page\n/Parent 2 0 R\n/Resources <<\n/XObject <<\n"
        + res + ">>\n>>\n/MediaBox [ 0 0 595 842 ]\n/Contents [ 4 0 R ]\n>>\nendobj\n")
    put("%Image Transformation Matrix: width, skewX, skewY, height, xAnchor, yAnchor\n")

    # Seiteninhalt
    cs = "0.120000 0 0 0.120000 0 0 cm\n"
    for k, (sy, h) in enumerate(strips):
        last = k == n - 1
        ch = h - 1 if last else h
        # Windows: erste Streifen-Oberkante bei 7017, danach je Streifenhoehe nach unten;
        # beim letzten Streifen wird eine Zeile weniger gezeichnet (104 -> 103)
        top = 7017 - sy
        ya = top - ch
        cs += ("/P <</MCID 0>> BDC q\n"
               "%%Image Transformation Matrix: width, skewX, skewY, height, xAnchor, yAnchor\n"
               "%d 0 0 %d 0 %d cm\n/Image%d Do Q\n" % (W, ch, ya, k))
    put("%============= PCLm: FileBody: Page Content Stream object\n")
    offs[4] = len(out)
    put("4 0 obj\n<<\n/Length %d\n>>\nstream\n" % len(cs))
    put(cs)
    put("endstream\nendobj\n")

    # Streifen
    for k, (sy, h) in enumerate(strips):
        raw = gray[sy * W:(sy + h) * W]
        z = zlib.compress(raw, 6)
        name = "WhiteStrip" if raw.count(255) == len(raw) else "ColorStrip"
        put("%============= PCLm: FileBody: Strip Stream: zlib Image \n")
        offs[5 + 2 * k] = len(out)
        put("%d 0 obj\n<<\n/Width %d\n/ColorSpace /DeviceGray\n/Height %d\n"
            "/Filter /FlateDecode\n/Subtype /Image\n/Length %d\n/Type /XObject\n"
            "/BitsPerComponent 8\n/Name /%s\n>>\nstream\n" % (5 + 2 * k, W, h, len(z), name))
        put(z)
        put("\nendstream\nendobj\n")
        put("%============= PCLm: Object - Image Transformation \n")
        offs[6 + 2 * k] = len(out)
        put("%d 0 obj\n<<\n/Length 14\n>>\nstream\nq /image Do Q\nendstream\nendobj\n" % (6 + 2 * k))

    put("%============= PCLm: FileBody: Object 1 - Catalog\n")
    offs[1] = len(out)
    put("1 0 obj\n<<\n/Type /Catalog\n/Pages 2 0 R\n>>\nendobj\n")
    put("%============= PCLm: FileBody: Object 2 - page tree \n")
    offs[2] = len(out)
    put("2 0 obj\n<<\n/Count 1\n/Kids [ 3 0 R ]\n/Type /Pages\n>>\nendobj\n")

    last_obj = 4 + 2 * n
    put("%============= PCLm: cross-reference section: object 0, 6 entries\n")
    xref = len(out)
    put("xref\n0 1\n0000000000 65535 f\n%d %d\n" % (3, last_obj - 2))
    for o in range(3, last_obj + 1):
        put("%010d 00000 n\n" % offs[o])
    put("1 2\n%010d 00000 n\n%010d 00000 n\n" % (offs[1], offs[2]))
    put("%============= PCLm: File Trailer\n")
    put("trailer\n<<\n/Size %d\n/Root 1 0 R\n>>\nstartxref\n%d\n%%%%EOF\n" % (last_obj + 1, xref))
    return bytes(out)



def read_pgm(path):
    d = open(path, "rb").read()
    m = re.match(rb"P5\s+(?:#[^\n]*\n\s*)*(\d+)\s+(\d+)\s+(\d+)\s", d)
    if not m:
        raise SystemExit("Kein gueltiges P5-PGM: %s" % path)
    w, h = int(m.group(1)), int(m.group(2))
    pix = d[m.end():]
    if (w, h) != (W, H):
        raise SystemExit("Unerwartete Bildgroesse %dx%d" % (w, h))
    return pix



#def read_pgm(path):
#    d = open(path, "rb").read()
#    m = re.match(rb"P5\s+(\d+)\s+(\d+)\s+(\d+)\s", d)
#    w, h = int(m.group(1)), int(m.group(2))
#    pix = d[m.end():]
#    if (w, h) != (W, H):
#        raise SystemExit("Unerwartete Bildgroesse %dx%d" % (w, h))
#    return pix


def find_device(arg=None):
    if arg:
        return arg
    for dev in sorted(glob.glob("/dev/usb/lp*")):
        return dev
    raise SystemExit("Keine /dev/usb/lp* gefunden (Drucker an? usblp geladen?)")


def main():
    args = sys.argv[1:]
    if not args:
        raise SystemExit(__doc__)
    src = args[0]
    out = dev = None
    if "--out" in args:
        out = args[args.index("--out") + 1]
    if "--device" in args:
        dev = args[args.index("--device") + 1]
    with tempfile.TemporaryDirectory() as tmp:
        pat = os.path.join(tmp, "p%03d.pgm")
        subprocess.check_call(["gs", "-q", "-dNOPAUSE", "-dBATCH", "-sDEVICE=pgmraw",
                               "-dTextAlphaBits=4", "-dGraphicsAlphaBits=4",
                               "-r%d" % DPI, "-g%dx%d" % (W, H), "-dFIXEDMEDIA",
                               "-dPDFFitPage",
                               "-sOutputFile=" + pat, src])
#        subprocess.check_call(["gs", "-q", "-dNOPAUSE", "-dBATCH", "-sDEVICE=pgmraw",
#                               "-dTextAlphaBits=4", "-dGraphicsAlphaBits=4",
#                               "-r%d" % DPI, "-g%dx%d" % (W, H), "-dPDFFitPage",
#                               "-sOutputFile=" + pat, src])
        pages = sorted(glob.glob(os.path.join(tmp, "p*.pgm")))
        for i, p in enumerate(pages, 1):
            job = build_pclm(read_pgm(p), jobid=i)
            if out:
                open(out if len(pages) == 1 else "%s.%d" % (out, i), "wb").write(job)
                print("Seite", i, "->", out)
                continue
            d = find_device(dev)
            with open(d, "wb", buffering=0) as f:
                f.write(job)
            print("Seite %d/%d gesendet (%d Bytes)" % (i, len(pages), len(job)))
            time.sleep(1)


if __name__ == "__main__":
    main()
```
//

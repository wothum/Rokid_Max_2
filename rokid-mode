#!/usr/bin/env python3
import ctypes
import re
import subprocess
import sys
import time

MODES = {
    "2d":      (0, "1920x1080", 60),
    "3d":      (1, "3840x1080", 60),
    "halfsbs": (2, "1920x1080", 60),
    "120hz":   (3, "1920x1080", 120),
    "3d-1200": (4, "3840x1200", 90),
}

VENDOR_ID = 0x04D2
PRODUCT_IDS = (0x2002, 0x162F)


def send_usb_mode(w_value: int) -> None:
    lib = ctypes.CDLL("libusb-1.0.so.0")
    lib.libusb_open_device_with_vid_pid.restype = ctypes.c_void_p
    lib.libusb_init(None)

    handle = None
    for pid in PRODUCT_IDS:
        handle = lib.libusb_open_device_with_vid_pid(None, VENDOR_ID, pid)
        if handle:
            break

    if not handle:
        sys.exit("Error: No Rokid glasses found on USB.")

    res = lib.libusb_control_transfer(
        ctypes.c_void_p(handle),
        ctypes.c_uint8(0x41),
        ctypes.c_uint8(0x01),
        ctypes.c_uint16(w_value),
        ctypes.c_uint16(0x01),
        None,
        ctypes.c_uint16(0),
        ctypes.c_uint32(1000),
    )
    if res < 0:
        sys.exit(f"Error: USB control transfer failed (code {res}).")


def find_and_apply_kscreen_mode(target_res: str, target_hz: int) -> None:
    ansi_escape = re.compile(r"\x1B\[[0-?]*[ -/]*[@-~]")
    # Matches "1:1920x1080@60.00" and captures ("1", "1920x1080@60.00", "60.00")
    pattern = re.compile(rf"\b(\d+):({re.escape(target_res)}@(\d+(?:\.\d+)?))")

    for _ in range(15):
        time.sleep(0.3)
        out = subprocess.check_output(["kscreen-doctor", "-o"], text=True)
        clean = ansi_escape.sub("", out)

        current_output = None
        for line in clean.splitlines():
            m_out = re.match(r"^Output:\s+\d+\s+(\S+)", line)
            if m_out:
                current_output = m_out.group(1)
                continue

            if current_output and "Modes:" in line:
                for mode_id, mode_label, hz_str in pattern.findall(line):
                    if abs(float(hz_str) - target_hz) < 1.5:
                        cmd = [
                            "kscreen-doctor",
                            f"output.{current_output}.enable",
                            f"output.{current_output}.mode.{mode_id}",
                            f"output.{current_output}.scale.1",
                        ]
                        subprocess.run(cmd, check=True)
                        print(f"Applied {mode_label} (mode.{mode_id}) on {current_output}")
                        return

    print(
        f"Warning: USB mode switched, but {target_res}@{target_hz} did not appear in kscreen-doctor."
    )


def main() -> None:
    if len(sys.argv) != 2 or sys.argv[1].lower() not in MODES:
        names = " | ".join(MODES.keys())
        sys.exit(f"Usage: {sys.argv[0]} [{names}]")

    choice = sys.argv[1].lower()
    w_value, target_res, target_hz = MODES[choice]

    send_usb_mode(w_value)
    print(f"Sent USB mode '{choice}' (wValue={w_value}), waiting for EDID...")
    find_and_apply_kscreen_mode(target_res, target_hz)


if __name__ == "__main__":
    main()


# Change log

## v2611.30.005

### Display

- Remove the step count and the remaining-time estimate.
- Redraw the device, network, clock and restart icons.
- Use the Segoe Fluent Icons network glyph when the font is installed.
- Move the progress percentage and its label to the right.

### Configuration

- Remove the `NoEstimateSteps` setting.

### Documentation

- Credit the TSBackground-SCCM source and include its MIT copyright notice.
- Add the test plan.

## v2611.27.004

### Display

- Show running, complete, failed, and unknown task sequence states.
- Present approximate progress, device details, elapsed time, and installation steps.
- Query local device and network details with `Get-CimInstance`.
- Align the status indicator with the installation step timeline.
- Write diagnostic entries to `osd-osd.log`.

### Task sequence setup

- Start the display asynchronously while the task sequence continues.
- Preserve the original failure code after error handling when enabled.
- Document package, distribution, boot image, reboot, and unattend setup.

### Documentation

- Include synthetic Signal Ridge Labs preview data.
- Credit Microsoft Learn and related ConfigMgr guidance.
- License the source under MIT.

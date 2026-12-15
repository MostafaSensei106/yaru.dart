# PR #1109 visual comparison

Screenshots for https://github.com/ubuntu/yaru.dart/pull/1109 and issue #1088.

- Flutter before: 90916be13dbb9a159ef0f3853db5bfe3797d815a.
- Flutter after: e79c548c91938457ae433de61115e8539091ba6b.
- Both use the repository example, opened on its existing DialogPage, with YaruVariant.orange and an explicitly selected light/dark theme.
- GTK reference: a small native GTK4 example with Gtk.ApplicationWindow and Gtk.Dialog. The GTK shell around Flutter is GTK3; it is not used as the GTK4 reference.
- Host: CachyOS, Hyprland/XWayland, 100% scale. Window dimensions: 1000 x 720 physical pixels. These were not captured on Ubuntu.
- Theme: official Ubuntu 26.04 package yaru-theme-gtk_26.04.5.1ubuntu_all.deb from https://mirrors.edge.kernel.org/ubuntu/pool/main/y/yaru-theme/ . Extracted locally without installing or changing desktop settings.
- GTK: 4.24. Flutter: 3.50.3 / Dart 3.14.3.
- GTK user configuration was isolated, and compositor borders were disabled for the capture windows. No screenshot color adjustments were made; ImageMagick only assembled the captures and added labels.
- Capture-only workaround: removed the unused handy_window dependency from both temporary examples because its locally installed native plugin recurses during drawing on this host. No library source or theme code was changed for capture. Flutter used software rendering for both versions.
- Pixel checks: light windows #FFFFFF / #FAFAFA / #FAFAFA; dark windows #202020 / #2C2C2C / #2C2C2C; dark dialog bodies #1A1A1A / #232323 / #2C2C2C.

The images are hosted on a separate asset branch so PR #1109's source and golden diff remain unchanged. No goldens were regenerated and no test suite was rerun for this screenshot-only update.

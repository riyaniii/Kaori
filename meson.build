project('kaori',
          version: '1.0.0',
    meson_version: '>= 1.0.0',
  default_options: [ 'warning_level=2', 'werror=false', ],
)

i18n = import('i18n')
gnome = import('gnome')




subdir('data')
subdir('src')
subdir('po')

gnome.post_install(
     glib_compile_schemas: true,
    gtk_update_icon_cache: true,
  # A missing tool makes `meson install` fail, and macOS and conda-forge do not ship it.
  update_desktop_database: find_program('update-desktop-database', required: false).found(),
)

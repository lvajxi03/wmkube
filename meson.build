project(
  'wmkube',
  'c',
  version: '0.0.1',
  default_options: [
    'warning_level=3',
    'c_std=c23'
  ]
)

x11_dep = dependency('x11', required: true)
xpm_dep = dependency('xpm', required: true)

inc_dir = include_directories(['include', 'pixmaps'])
src_files = files(
  'src/main.c',
  'src/app.c',
)

executable(
    'wmkube',
    src_files,
    include_directories: inc_dir,
    dependencies: [x11_dep, xpm_dep],
    install: true
)

# .desktop file
install_data(
  'data/wmkube.desktop',
  install_dir: get_option('datadir') / 'applications'
)

# .svg icon
install_data(
  'data/wmkube.svg',
  install_dir: get_option('datadir') / 'icons/hicolor/scalable/apps'
)


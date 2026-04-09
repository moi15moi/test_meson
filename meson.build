project(
    'example',
    'c',
    default_options: ['buildtype=release'],
    meson_version: '>=1.3.0',
    version: '1.1.0',
)

py = import('python').find_installation(pure: false)

library(
    'example',
    ['example.c'],
    c_args : ['-DAPI_EXPORTS'],
    install : true,
    install_dir: join_paths(py.get_install_dir(), 'example_c_lib'),
)

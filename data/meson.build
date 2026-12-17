systemd_units = [
  'hexagonrpcd-adsp-rootpd.service',
  'hexagonrpcd-adsp-sensorspd.service',
  'hexagonrpcd-sdsp.service',
]

systemd = dependency('systemd', required: false)
if systemd.found()
  systemd_unit_dir = systemd.get_variable(pkgconfig: 'systemdsystemunitdir')
else
  systemd_unit_dir = get_option('prefix') / 'lib/systemd/system'
endif

foreach unit : systemd_units
  configure_file(
    input: unit + '.in',
    output: unit,
    configuration: { 'bindir': get_option('prefix') / get_option('bindir') },
    install: true,
    install_dir: systemd_unit_dir,
  )
endforeach

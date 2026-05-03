# EEM - Electricity Meter Calibration Software

**EEM software updates** - A professional calibration and testing solution for electricity meters across various test bench configurations.

## Project Overview

EEM is a comprehensive software suite designed for meter calibration, testing, and validation. The software is providing a robust platform for meter testing operations.

## Key Features

### Core Calibration & Testing Capabilities
- **Sequence Testing**: Comprehensive accuracy, repeatability, and dial testing
- **Multiple Meter Support**: Single-phase (1P), two-phase (2P), and three-phase (3P) meters
- **Advanced Test Modes**: Four-quadrant testing, harmonic injection, reactive power control
- **Dial Testing**: Real-time pulse counting and energy reading validation
- **Influence Testing**: Load point analysis with customizable parameters

### Test Bench Support
- **Type-D Bench**: Standard test bench configurations
- **Type-G Bench**: Enhanced three-phase capabilities with multi-loop support
- **Hybrid Benches**: Frequency variation and mixed configurations
- **Portable Systems**: YCSS-101, YC99T, and other portable calibrators

### Reference Meters
- K6/K8 standard meters with advanced reactive power control
- Radian RD series meters
- ZERA COM5003 three-phase comparators
- Multiple third-party meter integrations

### Advanced Features
- **Fine-Tuning**: Precision calibration achieving 0.01% accuracy
- **Multi-Bench Operations**: Parallel testing across multiple systems
- **Harmonic Testing**: Superposition harmonic injection and analysis
- **DLMS Protocol Support**: Automatic meter data retrieval
- **Vector Diagrams**: Real-time visualization with RYB color coding
- **Database Integration**: SQL Server and SQLite support for data management
- **Report Generation**: Multiple Excel template formats and PDF export
- **Daemon Process**: Background monitoring for test bench health and anomalies

### Data Management & Reporting
- Custom Excel template support (.xlsx, .xlsm, .xls)
- Multiple report formats (India, PLN, AIR-E standards)
- Automatic log viewer for test diagnostics
- Text, PDF, and XML export capabilities
- 12+ error readings per test point storage

## Release History

### Latest Release: v1.4.47
- ZERA COM5003 three-phase comparator integration
- New Excel templates for enhanced printout capabilities
- YC99T portable calibrator integration

### Notable Recent Updates

**v1.4.46** - Major Feature Release
- New AutoUpdater implementation for automatic software updates
- Improved meter test program with enhanced logging
- New Printout application for modernized reporting
- Daemon process for test bench monitoring
- YC99T_Controller command-line tool for portable systems

**v1.4.45** - Sequence Testing Enhancements
- CT ratio calculation in dial test readout
- Multi-threading optimization
- ZERA EPZ 303 standard meter compatibility
- D-type bench fine-tuning improvements

**v1.4.43** - Database & DLL Improvements
- SQL database synchronization tool
- Enhanced ctrcomm.dll with high-resolution timers
- Improved performance for Type-D benches
- No-load test percentage adjustment

**v1.4.41** - Vector & Database Features
- Vector diagram display with multiple color schemes
- SQL Server/SQLite database integration
- Toolkit program gating test functionality
- Multi-serial parallel communication

**v1.4.40** - Fine-Tuning Framework
- Manual fine-tuning without standard meter
- Radian RD meter real-time data reading
- Four-quadrant repeatability testing
- Temperature monitoring (TH11S thermohygrometer)

## System Requirements

- Windows-based test bench systems
- Multiple serial and TCP/IP connectivity options
- Compatible with various power sources and reference meters
- Database support for test data archival

## File Structure

- `MeterTest.exe` - Main sequence testing application
- `Yc189d_toolkit.exe` - Toolkit program for manual control
- `prjErrCalMgr.dll` - Error calculation manager
- `DeviceControl.dll` - Device communication control
- `Ctrcomm.dll` - Advanced communication library
- `DataManage.exe` / `QueryData.exe` - Test data management tools
- `AutoUpdater.exe` - Automatic update manager
- Excel report templates (.xls, .xlsx, .xlsm)

## Usage Documentation

For detailed usage guides and tutorials, refer to the [Wiki](https://github.com/GenyEEM/Updates/wiki)

### Resources
- [YC99T_Controller User Guide](https://github.com/GenyEEM/Updates/wiki/YC99T_Controller-Command-Line-User-Guide)
- [DLL Registration Guide](https://github.com/GenyEEM/Updates/wiki/How-to-register-a-DLL)
- [YouTube Channel](https://www.youtube.com/watch?v=KW4KWEsAHXk) - Video tutorials

## Download Latest Updates

All software updates and releases are available in the [Releases](https://github.com/GenyEEM/Updates/releases) section.

## Support & Contributing

For issues, feature requests, or contributions, please visit the repository's [Issues](https://github.com/GenyEEM/Updates/issues) section.

## License

This project is proprietary EEM software. For licensing information, please contact the maintainers.

---

**Repository**: GenyEEM/Updates  
**Primary Language**: Pascal (68.1%)  
**Last Updated**: 2026-05-03

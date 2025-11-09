# Similar HDF5 Wrapper Tooling

This document catalogs similar tooling to `fast5_research` - libraries that provide domain-specific, high-level interfaces on top of HDF5 files.

## How fast5_research Works

`fast5_research` wraps HDF5 files for Oxford Nanopore sequencing data by:
- **Inheriting from `h5py.File`** to provide HDF5 access
- **Providing domain-specific methods** (e.g., `get_read()`, `get_raw()`, `get_basecall_data()`)
- **Enforcing data schemas** through validation methods
- **Abstracting HDF5 paths** with constants like `__raw_path__`, `__channel_meta_path__`
- **Type conversion and sanitization** for reading/writing data
- **Supporting both single-read and bulk file formats** (Fast5 and BulkFast5 classes)

## Similar Tools by Domain

### 1. Neuroscience

#### PyNWB (Neurodata Without Borders)
- **URL**: https://github.com/NeurodataWithoutBorders/pynwb
- **Purpose**: Unified format for cellular neurophysiology data
- **Storage**: HDF5 files (with optional Zarr backend)
- **Similarity**: Like fast5_research, provides high-level API for specific data structures (timeseries, electrode data, behavioral data) with schema validation
- **Key Features**:
  - Object-oriented API for neurophysiology data
  - Schema-based validation (NWB schema)
  - Supports multiple backends (HDF5, Zarr)
  - Built on h5py

#### NSDF (Neuroscience Simulation Data Format)
- **Purpose**: Format for neuroscience simulation outputs
- **Storage**: HDF5
- **Similarity**: Domain-specific wrapper for simulation data across scales

### 2. Genomics & Single-Cell Biology

#### AnnData (h5ad format)
- **URL**: https://anndata.readthedocs.io/
- **Purpose**: Annotated data matrices for single-cell genomics
- **Storage**: HDF5 (h5ad format)
- **Similarity**: Provides specialized interface for matrix data with observations and features, similar to how fast5_research handles signal and event data
- **Key Features**:
  - Sparse matrix support
  - Lazy loading and subsetting
  - Out-of-core operations
  - Widely used in Scanpy ecosystem

### 3. Microscopy & Imaging

#### OME-NGFF / OME-Zarr
- **URL**: https://ngff.openmicroscopy.org/
- **Purpose**: Next-generation bioimaging format
- **Storage**: Originally HDF5, now primarily Zarr (but conceptually similar)
- **Similarity**: Domain-specific wrapper for microscopy images with metadata
- **Key Features**:
  - Multi-scale image pyramids
  - Metadata schemas for microscopy
  - Cloud-optimized storage

### 4. Climate & Environmental Science

#### NetCDF4 / h5netcdf
- **URL**: https://h5netcdf.org/
- **Purpose**: Network Common Data Form for array-oriented scientific data
- **Storage**: NetCDF4 is built on HDF5
- **Similarity**: Provides climate/weather-specific abstractions over HDF5
- **Key Features**:
  - h5netcdf reads NetCDF4 via h5py (bypassing C library)
  - Used with xarray for labeled multi-dimensional arrays
  - Standard in climate science

### 5. General Scientific Data

#### PyTables
- **URL**: https://www.pytables.org/
- **Purpose**: Managing hierarchical datasets and tables
- **Storage**: HDF5
- **Similarity**: More general-purpose but provides table-oriented abstraction over HDF5
- **Key Features**:
  - Table data structure focus
  - Built-in compression (Zlib, LZO, bzip2, Blosc)
  - Sophisticated indexing and queries
  - Out-of-core computation
- **Note**: Unlike fast5_research which inherits from h5py.File, PyTables has its own API

### 6. Machine Learning

#### Keras/TensorFlow Model Saving
- **Purpose**: Persist neural network models and weights
- **Storage**: HDF5 (.h5 format) or SavedModel
- **Similarity**: Uses HDF5 as serialization format for complex nested structures
- **Key Features**:
  - Saves architecture and weights
  - Custom layer support
  - Integration with scikit-learn via wrappers

## General-Purpose HDF5 Wrappers

### Versioned HDF5
- **URL**: https://github.com/deshaw/versioned-hdf5
- **Purpose**: Add versioning/git-like semantics to HDF5
- **Similarity**: Wraps h5py to add copy-on-write and version control
- **Approach**: Uses delegation pattern rather than inheritance

### hickle
- **URL**: https://github.com/telegraphic/hickle
- **Purpose**: HDF5-based pickle replacement
- **Similarity**: Higher-level interface for arbitrary Python objects
- **Approach**: Automatically serializes Python data structures to HDF5

### h5preserve
- **Purpose**: Define custom save/load for classes in HDF5
- **Similarity**: Thin wrapper around h5py inspired by CAMEL
- **Approach**: User-defined dumper/loader functions per class

### deepdish
- **URL**: https://github.com/uchicago-cs/deepdish
- **Purpose**: Flexible HDF5 saving/loading
- **Similarity**: Pickle-like ease of use for HDF5
- **From**: University of Chicago

### h5py_wrapper
- **URL**: https://github.com/INM-6/h5py_wrapper
- **Purpose**: Conveniently store nested Python dictionaries
- **Similarity**: Simplifies common use patterns

### h5rdmtoolbox
- **URL**: https://pypi.org/project/h5rdmtoolbox/
- **Purpose**: FAIR research data management
- **Similarity**: Adds standard names, conventions, and interfaces (e.g., xarray)
- **Approach**: Wrapper module on top of h5py

## Design Patterns

### Inheritance vs. Composition

**fast5_research approach**: Inherits from `h5py.File`
```python
class Fast5(h5py.File):
    def __init__(self, fname, read='r'):
        super(Fast5, self).__init__(fname, read)
```

**Alternative approach**: Many newer libraries use **composition/delegation** instead:
- Hold reference to h5py object rather than inherit
- Recommended by h5py developers
- More flexible for complex wrappers

### Common Patterns in HDF5 Wrappers

1. **Path abstraction**: Define constants for HDF5 paths
   - fast5_research: `__raw_path__ = '/Raw/Reads'`

2. **Schema validation**: Ensure data conforms to expected structure
   - fast5_research: `validate_event_table()`, `convert_channel_id()`

3. **Type conversion**: Handle dtype conversions automatically
   - fast5_research: `_sanitize_data_for_writing()`, `_sanitize_data_for_reading()`

4. **Lazy loading**: Read data only when needed
   - Common in AnnData, PyTables

5. **Metadata as attributes**: Store metadata in HDF5 attributes
   - Universal pattern across all wrappers

6. **Versioning support**: Handle different schema versions
   - fast5_research: Handles old vs. new MinKNOW formats
   - NWB: Schema versioning

## Key Takeaways

1. **Domain-specific HDF5 wrappers are common** across scientific domains (genomics, neuroscience, microscopy, climate science)

2. **Most use h5py as foundation** but add:
   - Domain-specific abstractions
   - Schema validation
   - Convenience methods
   - Metadata standards

3. **Two main approaches**:
   - Inheritance from h5py.File (fast5_research, some others)
   - Composition/delegation (newer, more recommended)

4. **Similar design patterns** emerge independently:
   - Path constants
   - Metadata validation
   - Type conversion utilities
   - Support for multiple format versions

5. **HDF5 is widely used** as the storage backend for complex scientific data structures across many fields

## Additional Resources

- h5py documentation: https://docs.h5py.org/
- HDF Group: https://www.hdfgroup.org/
- Related Projects: https://docs.h5py.org/en/stable/related_projects.html

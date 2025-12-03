# Performance Improvements for CROWN Example Code

This document identifies slow or inefficient code patterns in the repository and suggests improvements.

## Executive Summary

After analyzing the codebase, I've identified several areas where performance could be improved. The main issues relate to:
1. Redundant include statements across all source files
2. Repetitive function calls that could be parameterized or batched
3. Potential for code generation optimization
4. String literal duplication

---

## Issue 1: Redundant Include Statements in Every Source File

### Location
All `.cxx` files in `src/` directories (e.g., `src/global/`, `src/ee/`, `src/mm/`, `src/tt/`, `src/mt/`, `src/et/`, `src/em/`)

### Problem
Every source file includes the exact same set of ~33 header files:

```cpp
#include "ROOT/RDataFrame.hxx"
#include "ROOT/RDFHelpers.hxx"
#include "RooTrace.h"
#include "TStopwatch.h"
#include <ROOT/RLogger.hxx>
#include "include/utility/Logger.hxx"
#include <TFile.h>
#include <TMap.h>
#include <filesystem>
#include <TObjString.h>
#include <TTree.h>
#include <TVector.h>
#include "onnxruntime_cxx_api.h"
#include <regex>
#include <string>
#include "include/utility/OnnxSessionManager.hxx"
#include "include/utility/CorrectionManager.hxx"
#include "include/genparticles.hxx"
#include "include/htxs.hxx"
#include "include/jets.hxx"
#include "include/lorentzvectors.hxx"
#include "include/met.hxx"
#include "include/ml.hxx"
#include "include/metfilter.hxx"
#include "include/pairselection.hxx"
#include "include/tripleselection.hxx"
#include "include/physicsobjects.hxx"
#include "include/quantities.hxx"
#include "include/reweighting.hxx"
#include "include/scalefactors.hxx"
#include "include/topreco.hxx"
#include "include/triggers.hxx"
#include "include/fakefactors.hxx"
```

### Impact
- **Compilation time**: Each source file independently parses all 33 headers, increasing total compilation time significantly
- **Code maintainability**: Changes to the include list require updating every source file
- **Binary size**: Potential code bloat if templates are instantiated multiple times

### Recommended Improvement
1. Create a single precompiled header (PCH) file:

```cpp
// include/crown_pch.hxx
#pragma once

#include "ROOT/RDataFrame.hxx"
#include "ROOT/RDFHelpers.hxx"
#include "RooTrace.h"
#include "TStopwatch.h"
#include <ROOT/RLogger.hxx>
#include "include/utility/Logger.hxx"
// ... rest of includes
```

2. Or create a single "common includes" header:

```cpp
// include/common.hxx
#pragma once
// All common includes here
```

Then each source file only needs:
```cpp
#include "include/common.hxx"
```

**Estimated Impact**: 30-50% reduction in compilation time for incremental builds.

---

## Issue 2: Highly Repetitive Sequential Function Calls with Variations

### Location
Multiple files including:
- `src/global/GoodJets.cxx` (89 sequential dataframe operations)
- `src/global/JetEnergyCorrection.cxx` (58 sequential operations)
- `src/tt/BasicJetQuantities.cxx` (444 sequential operations!)
- `src/tt/btagging_SF.cxx` (53 sequential operations)

### Problem
The code follows a pattern of sequential dataframe operations where each variation (e.g., different systematic uncertainties) is processed separately:

```cpp
auto df1 = physicsobject::CutPt(df0, "Jet_pt_corrected", "PG_internal_quantity_25", 30);
auto df2 = physicsobject::CutPt(df1, "Jet_pt_corrected__jesUncFlavorQCDUp", "PG_internal_quantity_25__jesUncFlavorQCDUp", 30);
auto df3 = physicsobject::CutPt(df2, "Jet_pt_corrected__jesUncHFDown", "PG_internal_quantity_25__jesUncHFDown", 30);
// ... 85+ more lines like this
```

### Impact
- **Runtime**: Sequential operations on the dataframe cannot be parallelized effectively
- **Memory**: Each intermediate `df` variable holds a reference, increasing memory pressure
- **Maintainability**: Adding a new systematic variation requires changes in multiple places

### Recommended Improvement

**Note on RDataFrame optimization**: RDataFrame already uses lazy evaluation and automatic parallelization, so the sequential operations are optimized into an efficient computation graph at runtime. The main concern here is **code maintainability** rather than runtime performance.

1. **Use loop-based code generation for maintainability**:

```cpp
// Define variation suffixes once
const std::vector<std::string> jesSuffixes = {
    "", "__jesUncFlavorQCDUp", "__jesUncHFDown", "__jesUncRelativeBalUp",
    // ... etc
};

// Apply operations in a loop - same runtime performance, better maintainability
ROOT::RDF::RNode df = df0;
for (const auto& suffix : jesSuffixes) {
    df = physicsobject::CutPt(df, 
        "Jet_pt_corrected" + suffix, 
        "PG_internal_quantity_25" + suffix, 
        30);
}
```

2. **Consider improving the code generator**: Since this code appears to be auto-generated, updating the generator to produce loop-based code would reduce the size of generated files and make debugging easier.

**Estimated Impact**: Primarily improved **code maintainability** and reduced generated file sizes. RDataFrame's lazy evaluation means runtime should remain similar.

---

## Issue 3: String Literal Duplication

### Location
Throughout the codebase, particularly in:
- `src/tt/btagging_SF.cxx`
- `src/global/JetEnergyCorrection.cxx`
- All files with systematic variations

### Problem
The same string literals are repeated hundreds of times:

```cpp
// This string appears 53 times in btagging_SF.cxx:
"data/jsonpog-integration/POG/BTV/2018_UL/btagging.json.gz"

// This pattern appears 29 times in JetEnergyCorrection.cxx:
"data/jsonpog-integration/POG/JME/2018_UL/jet_jerc.json.gz"
```

### Impact
- **Binary size**: String literals are stored in the binary, even if identical
- **Maintainability**: Updating file paths requires many changes
- **Error-prone**: Typos in duplicated strings are hard to catch

### Recommended Improvement
Define constants for repeated strings:

```cpp
namespace constants {
    constexpr const char* BTAG_JSON = "data/jsonpog-integration/POG/BTV/2018_UL/btagging.json.gz";
    constexpr const char* JET_JERC_JSON = "data/jsonpog-integration/POG/JME/2018_UL/jet_jerc.json.gz";
    constexpr const char* DEEPJET_SHAPE = "deepJet_shape";
}
```

**Estimated Impact**: Reduced binary size and improved maintainability.

---

## Issue 4: Absolute Path Includes in Main Config File

### Location
`config_ttbar_2018.cxx`, lines 35-141

### Problem
The main config file includes headers using absolute paths:

```cpp
#include "/work/sbrommer/ppp_presentation/correction_manager/build/config_ttbar_2018_generated_code/include/global/SampleFlags.hxx"
#include "/work/sbrommer/ppp_presentation/correction_manager/build/config_ttbar_2018_generated_code/include/global/Lumi.hxx"
// ... 100+ more absolute path includes
```

### Impact
- **Portability**: Code will only compile on the specific system where these paths exist
- **Reproducibility**: Other developers cannot build the code
- **CI/CD**: Automated builds will fail

### Recommended Improvement
1. Use relative paths or include paths configured in the build system:

```cpp
#include "generated_code/include/global/SampleFlags.hxx"
```

2. Or configure the include path in CMakeLists.txt:

```cmake
target_include_directories(crown PRIVATE 
    ${CMAKE_CURRENT_SOURCE_DIR}/generated_code/include
)
```

**Estimated Impact**: Enables portability and reproducible builds.

---

## Issue 5: Sequential RDataFrame Chain Without Multi-threading Optimization

### Location
All source files in `src/` that create dataframe chains

### Problem
The RDataFrame operations are chained sequentially without explicit multi-threading configuration:

```cpp
auto df1 = physicsobject::CutPt(df0, ...);
auto df2 = physicsobject::CutEta(df1, ...);
// etc.
```

### Impact
By default, ROOT's RDataFrame may not utilize all available CPU cores efficiently.

### Recommended Improvement
Enable implicit multi-threading at the start of the analysis:

```cpp
// At the beginning of config_ttbar_2018.cxx, after includes:
ROOT::EnableImplicitMT();  // Use all available cores

// Or with specific thread count:
ROOT::EnableImplicitMT(8);  // Use 8 threads
```

Also consider:
```cpp
// Set the chunk size for better load balancing
ROOT::RDF::RNode::SetDefaultChunkSize(1000);
```

**Estimated Impact**: 2-8x speedup on multi-core systems.

---

## Issue 6: Large Functions Without Inlining Hints

### Location
Functions like `BasicJetQuantities_tt` in `src/tt/BasicJetQuantities.cxx` (480+ lines)

### Problem
Very large functions with hundreds of sequential operations may not be optimized well by the compiler.

### Impact
- Poor instruction cache utilization
- Missed inlining opportunities for small helper functions

### Recommended Improvement
1. Break large functions into smaller helper functions
2. Use `inline` or `__attribute__((always_inline))` for small functions
3. Consider using templates for compile-time code generation

---

## Summary of Recommended Actions

| Priority | Issue | Estimated Effort | Expected Impact |
|----------|-------|------------------|-----------------|
| High | Enable ImplicitMT | Low (1 line) | 2-8x speedup |
| High | Fix absolute includes | Medium | Enables builds |
| Medium | Precompiled headers | Medium | 30-50% compile time |
| Medium | String constants | Low | Better maintainability |
| Low | Loop-based code generation | Medium | Better maintainability |
| Low | Function decomposition | High | Improved caching |

---

## How to Apply These Improvements

1. **Quick wins**: Add `ROOT::EnableImplicitMT()` to the main config file
2. **Medium effort**: Create common include headers, define string constants
3. **Long-term**: Refactor code generation to produce more optimized output

---

*Document generated as part of code quality improvement initiative.*

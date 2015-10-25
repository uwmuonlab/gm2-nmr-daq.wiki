## The Data
The place I start with the data is the crunched data with all DAQ channels integrated into a single file.  I've started writing a library of convenience/analysis class and functions for dealing the shimming data [here](https://github.com/uwmuonlab/gm2-field-core).  Each file current has three TTrees with TBranches.  Each TBranch attaches to a single struct.

1. t_sync
    1. platform
    1. laser
    1. ctec
1. t_envi
    1. envi
1. t_tilt
    1. tilt

## The Data Structures

```
struct platform_t {
  Double_t sys_clock[28];
  Double_t gps_clock[28];
  Double_t dev_clock[28];
  Double_t snr[28];
  Double_t len[28];
  Double_t freq[28];
  Double_t ferr[28];
  Double_t freq_zc[28];
  Double_t ferr_zc[28];
  UShort_t health[28];
  UShort_t method[28];
  UShort_t trace[28][10000];
};

struct hamar_t {
  Int_t midas_time;
  Float_t r_1;
  Float_t z_1;
  Float_t phi_1;
  Float_t r_2;
  Float_t z_2;
  Float_t phi_2;
};

struct capacitec_t {
  Int_t midas_time;
  Float_t outer_lo;
  Float_t inner_up;
  Float_t inner_lo;
  Float_t outer_up;
};

struct scs2000_t {
  Int_t midas_time;
  Float_t temp[8];
  Float_t ctec[4];
};

struct tilt_sensor_t {
  Int_t midas_time;
  Int_t temp;
  Int_t phi;
  Int_t rad;
};
```

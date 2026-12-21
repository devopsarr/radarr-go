# MediaInfoAudioStreamResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Language** | Pointer to **NullableString** |  | [optional] 
**Codec** | Pointer to **NullableString** |  | [optional] 
**Profile** | Pointer to **NullableString** |  | [optional] 
**Bitrate** | Pointer to **int64** |  | [optional] 
**Channels** | Pointer to **float64** |  | [optional] 
**ChannelPositions** | Pointer to **NullableString** |  | [optional] 
**Title** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewMediaInfoAudioStreamResource

`func NewMediaInfoAudioStreamResource() *MediaInfoAudioStreamResource`

NewMediaInfoAudioStreamResource instantiates a new MediaInfoAudioStreamResource object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMediaInfoAudioStreamResourceWithDefaults

`func NewMediaInfoAudioStreamResourceWithDefaults() *MediaInfoAudioStreamResource`

NewMediaInfoAudioStreamResourceWithDefaults instantiates a new MediaInfoAudioStreamResource object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLanguage

`func (o *MediaInfoAudioStreamResource) GetLanguage() string`

GetLanguage returns the Language field if non-nil, zero value otherwise.

### GetLanguageOk

`func (o *MediaInfoAudioStreamResource) GetLanguageOk() (*string, bool)`

GetLanguageOk returns a tuple with the Language field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguage

`func (o *MediaInfoAudioStreamResource) SetLanguage(v string)`

SetLanguage sets Language field to given value.

### HasLanguage

`func (o *MediaInfoAudioStreamResource) HasLanguage() bool`

HasLanguage returns a boolean if a field has been set.

### SetLanguageNil

`func (o *MediaInfoAudioStreamResource) SetLanguageNil(b bool)`

 SetLanguageNil sets the value for Language to be an explicit nil

### UnsetLanguage
`func (o *MediaInfoAudioStreamResource) UnsetLanguage()`

UnsetLanguage ensures that no value is present for Language, not even an explicit nil
### GetCodec

`func (o *MediaInfoAudioStreamResource) GetCodec() string`

GetCodec returns the Codec field if non-nil, zero value otherwise.

### GetCodecOk

`func (o *MediaInfoAudioStreamResource) GetCodecOk() (*string, bool)`

GetCodecOk returns a tuple with the Codec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCodec

`func (o *MediaInfoAudioStreamResource) SetCodec(v string)`

SetCodec sets Codec field to given value.

### HasCodec

`func (o *MediaInfoAudioStreamResource) HasCodec() bool`

HasCodec returns a boolean if a field has been set.

### SetCodecNil

`func (o *MediaInfoAudioStreamResource) SetCodecNil(b bool)`

 SetCodecNil sets the value for Codec to be an explicit nil

### UnsetCodec
`func (o *MediaInfoAudioStreamResource) UnsetCodec()`

UnsetCodec ensures that no value is present for Codec, not even an explicit nil
### GetProfile

`func (o *MediaInfoAudioStreamResource) GetProfile() string`

GetProfile returns the Profile field if non-nil, zero value otherwise.

### GetProfileOk

`func (o *MediaInfoAudioStreamResource) GetProfileOk() (*string, bool)`

GetProfileOk returns a tuple with the Profile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfile

`func (o *MediaInfoAudioStreamResource) SetProfile(v string)`

SetProfile sets Profile field to given value.

### HasProfile

`func (o *MediaInfoAudioStreamResource) HasProfile() bool`

HasProfile returns a boolean if a field has been set.

### SetProfileNil

`func (o *MediaInfoAudioStreamResource) SetProfileNil(b bool)`

 SetProfileNil sets the value for Profile to be an explicit nil

### UnsetProfile
`func (o *MediaInfoAudioStreamResource) UnsetProfile()`

UnsetProfile ensures that no value is present for Profile, not even an explicit nil
### GetBitrate

`func (o *MediaInfoAudioStreamResource) GetBitrate() int64`

GetBitrate returns the Bitrate field if non-nil, zero value otherwise.

### GetBitrateOk

`func (o *MediaInfoAudioStreamResource) GetBitrateOk() (*int64, bool)`

GetBitrateOk returns a tuple with the Bitrate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBitrate

`func (o *MediaInfoAudioStreamResource) SetBitrate(v int64)`

SetBitrate sets Bitrate field to given value.

### HasBitrate

`func (o *MediaInfoAudioStreamResource) HasBitrate() bool`

HasBitrate returns a boolean if a field has been set.

### GetChannels

`func (o *MediaInfoAudioStreamResource) GetChannels() float64`

GetChannels returns the Channels field if non-nil, zero value otherwise.

### GetChannelsOk

`func (o *MediaInfoAudioStreamResource) GetChannelsOk() (*float64, bool)`

GetChannelsOk returns a tuple with the Channels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannels

`func (o *MediaInfoAudioStreamResource) SetChannels(v float64)`

SetChannels sets Channels field to given value.

### HasChannels

`func (o *MediaInfoAudioStreamResource) HasChannels() bool`

HasChannels returns a boolean if a field has been set.

### GetChannelPositions

`func (o *MediaInfoAudioStreamResource) GetChannelPositions() string`

GetChannelPositions returns the ChannelPositions field if non-nil, zero value otherwise.

### GetChannelPositionsOk

`func (o *MediaInfoAudioStreamResource) GetChannelPositionsOk() (*string, bool)`

GetChannelPositionsOk returns a tuple with the ChannelPositions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannelPositions

`func (o *MediaInfoAudioStreamResource) SetChannelPositions(v string)`

SetChannelPositions sets ChannelPositions field to given value.

### HasChannelPositions

`func (o *MediaInfoAudioStreamResource) HasChannelPositions() bool`

HasChannelPositions returns a boolean if a field has been set.

### SetChannelPositionsNil

`func (o *MediaInfoAudioStreamResource) SetChannelPositionsNil(b bool)`

 SetChannelPositionsNil sets the value for ChannelPositions to be an explicit nil

### UnsetChannelPositions
`func (o *MediaInfoAudioStreamResource) UnsetChannelPositions()`

UnsetChannelPositions ensures that no value is present for ChannelPositions, not even an explicit nil
### GetTitle

`func (o *MediaInfoAudioStreamResource) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *MediaInfoAudioStreamResource) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *MediaInfoAudioStreamResource) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *MediaInfoAudioStreamResource) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### SetTitleNil

`func (o *MediaInfoAudioStreamResource) SetTitleNil(b bool)`

 SetTitleNil sets the value for Title to be an explicit nil

### UnsetTitle
`func (o *MediaInfoAudioStreamResource) UnsetTitle()`

UnsetTitle ensures that no value is present for Title, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



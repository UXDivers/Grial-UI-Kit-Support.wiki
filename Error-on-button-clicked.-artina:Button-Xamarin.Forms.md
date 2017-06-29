<artina:Button
							Style="{DynamicResource PrimaryActionButtonStyle}"
							VerticalOptions="End"
							Text="Login"
							WidthRequest="{ artina:OnOrientationDouble
								LandscapePhone=200,
								LandscapeTablet=400 }"
							HorizontalOptions="{ artina:OnOrientationLayoutOptions
								PortraitPhone=Fill,
								LandscapePhone=Center,
								PortraitTablet=Fill,
								LandscapeTablet=Center }"
                                Clicked="OnCloseButtonClicked"
                        />




/////////////
Error message when button is clicked.

System.ArgumentOutOfRangeException has been thrown
Index was out ot range.  Must be non- negative and less than the size of the collection. Parameter name: index


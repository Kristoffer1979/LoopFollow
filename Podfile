target 'LoopFollow' do
  use_frameworks!

  pod 'ShareClient', :git => 'https://github.com/loopandlearn/dexcom-share-client-swift.git', :branch => 'loopfollow'

end

post_install do |installer|
  # Set minimum deployment target for all pods to match the app (suppresses deprecation warnings)
 installer.generated_projects.each { |p| p.targets.each { |t| t.build_configurations.each { |c| c.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '16.6' } } }
  end
end
